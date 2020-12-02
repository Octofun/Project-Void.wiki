I checked out the demo unit on RNNoise
* that was weird for one reason

The wasm file is not loaded separately, rather it has been directly integrated into the record.js file<br>
I am guessing for bandwidth savings(but that seems unlikely)

The thing that tipped me was the comments and the long function line. Devtools pretty printed it.

The first line was Module which was something I saw inside the web assembly module in libwebp. The debugger further strengthened the theory.

the link to that [record.js](https://github.com/Octofun/Project-Void/blob/main/record.js)