# JDSP48 audio for Super Mario Galaxy

## Audio quality

| Menu | Saved value | Interpolation |
| --- | --- | --- |
| Stock Switch | stock | Original Hagi path |
| Wii Classic+ (default) | jdsp48_hq | Original JDSP48 HQ table |
| Wii HQ | wii_hq | Neutral for identified music, Character otherwise |
| Wii Clarity | wii_clarity | Selective for all voices |

Wii HQ and Wii Clarity require Super Mario Galaxy 1.3.1. On the earlier supported build these choices use Stock Switch and log the reason. Existing Classic+ and Stock behavior is preserved. Missing or invalid quality values select Classic+.

The three additional tables and rendering arithmetic come directly from SuperNova2 commit 589e449f90fa922913b3b128e7aba7056e1e66e0. They add 3,735,552 bytes of read-only coefficients. Each voice reads one table with the existing adjacent-bank blend. No post-mix processing is added.

### Wii HQ routing

PCM is treated as streamed music. Both channels of the title, file select and observatory streams matched this path in a diagnostic run. This is a format heuristic. Non-musical PCM can also take this route.

For AFC voices, music_ids.inc stores 129 sorted 64-bit FNV-1a fingerprints of decoded attacks from this game's sequence and instrument banks. Each step XORs one unsigned 16-bit sample then multiplies by the FNV prime. The key starts at the first nonzero sample and covers 24 samples. The catalogue uses initial bank and program commands on reachable tracks, excludes ambiguous zones and removes potential overlaps with sound-effect programs. The Power Star and Grand Star fanfares use sequences here. There is no Galaxy 2 sample continuation.

Silent starts may defer classification. Unknown or truncated attacks and uncertain AFC entries use Character. Restart or a tick gap clears the decision. Continuous loops and pitch changes keep it. This cannot identify all musical instruments. Shared attacks, dynamic program changes and modified banks may produce different results.

## Playback

Use the Sound page to select Speakers, Audio Quality and Low Latency Audio. Restart the game to apply changes. Volume remains live. The active mode appears in the in-game Sound page. The two new preferences are independent. Stock Switch uses Hagi and SDL. Its low-latency option lowers the host drain target from two device periods to one. The guest still has internal buffering.

On supported Windows endpoints each Wii mode keeps the guest decoder, pitch clock, filters, sends, buses and master saturation. A fractional-delay table replaces the two supported voice interpolation operations before their existing filters. A continuous polyphase 3:2 FIR converts the final 80-frame mix to 120 frames at 48 kHz. A stereo selection requests the guest's stereo mode before initialization. With surround, the front buses arrive in right/left order and the rear pair is separate. The host writes FL, FR, zero, zero, SL, SR. There is no bass synthesis, equalizer or limiter.

## Ownership and timing

The generated code contains calls into the runtime. Only the two exact SMG1 build identities in tools/patches.py receive them. A mismatched instruction stops generation. The patch table participates in GAMELIB_ID. Rebuild the generator and regenerate game libraries after changing the patch table.

The guest owns voice state. One producer publishes complete FIR output with a monotonic frame count. A single event-driven IAudioClient3 consumer uses the negotiated shared period and current padding. The ring bounds bursts at 8192 frames. Its capacity is independent of the requested lead. The consumer never executes guest code. All three Wii modes use the same demand-controlled single-tick DMA and scene schedule, in whole 120-frame units. Low latency requests only the missing frames; standard buffering adds two negotiated periods of reserve, without changing the DSP or switching to the seven-subframe guest schedule. No controller code is changed.

The parallel AudioOut worker acknowledges complete submitted descriptors against delivered frames. It never sets the size of the endpoint request. For WebM, the video decoder lifetime selects the complete original guest movie mix via AudioOut/SDL. THP callback activity is held across idle callbacks. The direct path keeps its clock but is muted during movie playback and the bounded SDL tail drain. The shadow frame origin is rebased to delivered direct frames on return, rather than counting movie descriptors as direct output. Other AudioOut streams continue through SDL. Movie transitions and endpoint changes require in-game verification. Device errors log the compatibility path. Restart after changing devices for a fresh format negotiation and full stock timing if desired.

## Provenance and limits

The Classic+ table is an independently designed 32-tap fractional-delay filter targeting a measured phase-averaged magnitude response. It uses 1024 phases, mirrored storage and 19 pitch banks. The input history introduces about 14 source samples of delay relative to the original interpolation. The output FIR adds 36 input frames (1.125 ms). Neither number is an end-to-end measurement. The stereo FIR uses the same taps and arithmetic order. No Nebula source, Nintendo assets, generated guest functions or recorded samples are included.

The direct path targets Windows shared float32 at 48 kHz, stereo or six channels with a recognized speaker mask, and periods of 64 to 1024 frames. Other platforms use the existing backend. The native speaker query fix is independent of these preferences. Hardware and gameplay test coverage is documented in the review bundle. No assertion of physical latency parity is made.

For optional aggregate diagnostics set LARECOMP_JDSP_STATS=1 for a test process. Inspect the session log at exit for device cadence, render times, model estimates, gaps, channel peaks before volume, guard failures and fallback messages. No raw samples are written by this option. Timing histograms have a bounded final bucket. A nonzero count there limits percentile precision. Scripted inputs, muting, diagnostic fixtures and hardware measurements are separate from regular playback.
