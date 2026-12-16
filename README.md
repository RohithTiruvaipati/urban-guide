# Distributed Proxy Generation System

A Go pipeline for batch-generating editing proxies from camera footage. The producer queues one job per clip in Redis Streams. Independent workers run FFmpeg to produce ProRes 422 Proxy (`_Proxy.mov`) or H.264 (`_Proxy.mp4`) files.

## Quick start

Run the following blocks in the **same terminal**, from the repository root. Start with one camera clip in a dedicated folder, or use the six sample clips already in `test_footage/raw`.

### 1. Start Redis and build

Requirements are Go 1.24 or later, Docker with Compose, and `ffmpeg` and `ffprobe` on your PATH. On macOS, Homebrew can install FFmpeg with `brew install ffmpeg`. If you use Colima, start it before running Docker Compose.

```bash
# macOS with Colima only
# colima start

docker compose -f infra/docker-compose.yml up -d redis
docker exec proxy_system_redis redis-cli PING  # Expect PONG

mkdir -p bin
go build -o bin/proxy-producer ./cmd/producer
go build -o bin/proxy-worker ./cmd/worker
go build -o bin/proxy-monitor ./cmd/monitor
```

`yarn build` is a shortcut for the build commands.

### 2. Run on sample clips or your own footage

```bash
input_dir="$PWD/test_footage/raw"
# To use your own footage, uncomment this line and set your folder:
# input_dir="$HOME/Desktop/My Footage"

output_dir="$(mktemp -d "${TMPDIR:-/tmp}/proxy-test.XXXXXXXX")"
export PROXY_STREAM="proxy:demo:$(basename "$output_dir")"
export PROXY_GROUP=proxy_workers

./bin/proxy-worker --worker-id=alpha --claim-idle=600 &
alpha_pid=$!
./bin/proxy-worker --worker-id=beta --claim-idle=600 &
beta_pid=$!

./bin/proxy-producer \
  -input "$input_dir" \
  -output "$output_dir" \
  -codec prores \
  -res 1080p
printf '\nOutput folder: %s\n' "$output_dir"
```

The producer recursively scans the source folder. Pick a test folder with distinct clip basenames because outputs are written into a single directory. Wait for one `Completed` message per enqueued clip. With multiple clips, look for both worker IDs in the logs. Keep the original files in place while the workers are running.

### 3. Verify the proxies

Check for `codec_name=prores` and `profile=Proxy`. A 3840×2160 landscape source should produce a 1920×1080 proxy at the default resolution. The exact dimensions depend on the source aspect ratio.

```bash
for proxy in "$output_dir"/*_Proxy.mov; do
  printf '\n%s\n' "$(basename "$proxy")"
  ffprobe -v error -select_streams v:0 \
    -show_entries stream=codec_name,profile,width,height,avg_frame_rate \
    -of default=noprint_wrappers=1 "$proxy"
done

docker exec proxy_system_redis redis-cli XINFO GROUPS "$PROXY_STREAM"
# After the whole batch finishes, expect pending=0 and lag=0.

bash scripts/verify_premiere_compatibility.sh "$input_dir" "$output_dir"
open "$output_dir"  # macOS
```

The audit is a smoke check for frame counts and audio channel counts on regular files directly in the input directory. For nested footage, pass the directory containing the clips. For footage with multiple audio tracks, use `ffprobe` to compare the source and proxy stream by stream:

```bash
# Replace the path and run once for the original and once for the proxy.
ffprobe -v error -select_streams a \
  -show_entries stream=index,codec_name,channels -of csv=p=0 \
  "/path/to/clip.mov"
```

Each row represents one audio stream. The current FFmpeg command can drop additional audio tracks, and the Go verifier can still pass because it inspects only the first audio stream. In a two-mono-track test, the output retained one track. A worker can also acknowledge a job after logging a verification warning.

For an application-level check, import the original into Premiere Pro. In the Project panel, select **Proxy → Attach Proxies** and choose the matching `_Proxy.mov`. Use **Toggle Proxies** in the Program Monitor, then play and scrub near the beginning and end to check picture and audio sync. [Adobe's attachment guide](https://helpx.adobe.com/premiere/desktop/organize-media/ingest-proxy-workflow/attach-proxies-to-full-resolution-media.html)

When finished, stop the two workers from the same terminal:

```bash
kill "$alpha_pid" "$beta_pid"
```

## Architecture and recovery

1. The [producer](cmd/producer/main.go) probes each source with `ffprobe` and uses `XADD` to publish a job containing absolute input and output paths and encode settings.
2. Each [worker](cmd/worker/main.go) uses `XREADGROUP` to receive work. Redis tracks the job as pending until the worker calls `XACK`. FFmpeg reads and writes the media files directly. Workers on separate machines need the same paths mounted and accessible.
3. A worker checks for idle pending jobs with `XAUTOCLAIM` before reading a new one. A worker crash can leave an unacknowledged job available for reassignment. The same job can run more than once. Because encoding does not refresh the message's idle time, a slow encode can also be reclaimed. Duplicate attempts can write to the same path.

To try the [worker failover demo](scripts/demo_fault_tolerance.sh), run `bash scripts/demo_fault_tolerance.sh` after building. Use a disposable checkout and a dedicated test Redis instance because the script clears the default job stream and completion counter and replaces checked-in demo outputs. Run it in a fresh terminal so the custom stream from the quick start is out of scope. Recovery evidence is the surviving worker logging `RECLAIMED` for the same message ID picked up by the stopped worker, followed by completion of that job. A successful file audit alone does not establish that a reclaim occurred.

The proxy pipeline runs through the root Go module. The repository also contains older timeline-rendering code under `orchestrator/` and `worker/`.

## Benchmark results

Previously recorded single-host test using synthetic 4K UHD (3840×2160 at 30 fps) footage and 1080p ProRes Proxy output. The baseline is this project's own single worker. The timings measure the worker batch after jobs have been queued.

| Worker processes | Batch wall time | Speedup vs. 1 worker | Less wall time |
| --- | ---: | ---: | ---: |
| 1 | 19 s | 1.00× | Baseline |
| 2 | 14 s | 1.36× | 26.3% |
| 3 | 18 s | 1.06× | 5.3% |

Two worker processes produced the shortest time in this run. All workers shared one machine; the recorded timings cover that setup only. A comparison with Adobe Media Encoder and scaling across separate machines would require separate benchmarks.

To rerun with six stock clips, start from a disposable checkout and dedicated test Redis instance, build the binaries, then run `bash scripts/benchmark.sh 6` in a fresh terminal. The script clears the default Redis job stream and completion counter and recreates the benchmark output folders. Start with exactly the six stock clips in `test_footage/raw` for a comparable run. Timing starts after enqueueing and is reported in whole seconds.

## Verified output

- `go test -v ./...` passed the filename test and the 4K-to-ProRes integration test.
- A direct run of the Go transcoder on the six checked-in clips produced six 1920×1080 ProRes Proxy files. Each had 120 frames, the same duration as its source, and one mono audio track. This run tested the transcoder and file audit. The Redis worker demo and Premiere attachment are separate checks.

## License

MIT License
