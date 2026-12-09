# Transcription pagination on iOS

These recordings use synthetic transcription records on a local Firebase emulator and an iPhone 17 Pro simulator.

1. [Original retry loop](01-original-loop.mp4). On the older QA build, a failed page read after the library shrank left the button alternating between Load More and Loading.
2. [Retry fix](02-retry-fix.mp4). On the redesigned app the button disappears when ten documents shrink to one. A full first page could still show the button before another matching recording was confirmed.
3. [Selected-section fix](03-selected-section.mp4). Completed shows one recording in a library of exactly ten. Load More appears when three older completed recordings become available. A tap reveals all three and removes the button. The library then shrinks to one.
