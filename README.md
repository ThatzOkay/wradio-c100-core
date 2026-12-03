# wradio-c100-core

Async Rust DAB+ core for the wRadio C100 / Raontech-based USB DAB dongle
(VID:PID `16c0:05dc`), ported from the `wradio-c100` C++ codebase.

A plain, reusable DAB+ stack with no GUI dependencies.

## Features

- USB transport, register protocol, tuner bring-up and tuning (`usb`, `hal`, `tables`, `tuner`)
- Auto-reset on stuck tuning and USB disconnect/reconnect handling
- FIC parsing into an ensemble/service database (`fic`, `ensemble`, `service`)
- DAB+ MSC pipeline: subchannel open/close, Firecode frame sync, Reed-Solomon
  correction and access-unit splitting (`rs`, `dabplus`), producing raw AAC
  access units plus audio parameters
- Metadata: X-PAD framing, Dynamic Label / DL+, and MOT slideshow decoding
  (`pad`, `dls`, `mot`, `slideshow`)
- Persisted station database and presets, Synthetic Service Following and
  announcement switching (`store`, `service_following`, `announcements`)

The crate does not decode AAC to PCM itself; it outputs AAC access units.

## Usage

Add the crate and build with Cargo:

```sh
cargo build
```

A headless example is included:

```sh
# Sweep the full Band III channel table
cargo run --example scan_and_listen -- --scan

# Tune to a channel (kHz) and pick a service by name
cargo run --example scan_and_listen -- --frequency-khz 178352 --service-name "radio"

# Live playback by piping ADTS-framed AAC into a player
cargo run --example scan_and_listen -- --dump-aac - 2>/dev/null | ffplay -nodisp -autoexit -i -
```

Options: `--scan`, `--frequency-khz`, `--service-name`, `--store-path`,
`--fic-timeout-secs`, `--msc-timeout-secs`, `--tune-attempts`, `--dump-aac`.
Status output goes to stderr so stdout is safe to pipe.

## Status

Confirmed against real over-the-air broadcasts and hardware, except
reconnect-on-unplug, which still needs a physical unplug/replug to verify.
Service following and announcement switching are unit-tested but not yet wired
into the example.

## License

[MIT](LICENSE)
