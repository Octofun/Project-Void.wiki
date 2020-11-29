# Welcome to the Project-Void wiki!

Implementations of rnn-Noise library involving wasm were analyzed.

`startRecordingButton.addEventListener("click", function () {`
  
  `reset();`
  `lRecordingMsg.innerHTML='Recording in progress..';`

  `// Initialize recorder`
  `navigator.getUserMedia = navigator.getUserMedia || navigator.webkitGetUserMedia || navigator.mozGetUserMedia || navigator.msGetUserMedia;`
  `navigator.getUserMedia(`
    `{`
      `audio: true`
    `},`
    `function (e) {`
      `console.log("user consent");`

      `// creates the audio context`
      `window.AudioContext = window.AudioContext || window.webkitAudioContext;`
      `// context = new AudioContext({sampleRate: 48000});`
      `context = new AudioContext();`

      `// creates an audio node from the microphone incoming stream`
      `mediaStream = context.createMediaStreamSource(e);`

      `// onaudioprocess is triggered when bufferSize is full. Acceps power of two upto 16384.`
      `var bufferSize = BUFF_SIZE; `

      `//currently limited to single channel audio. Sterio is doable fairly easily.`
      `var numberOfInputChannels = 1;`
      `var numberOfOutputChannels = 1;`

      `if (context.createScriptProcessor) {`
        `recorder = context.createScriptProcessor(bufferSize, numberOfInputChannels, numberOfOutputChannels);`
      `} else {`
        `recorder = context.createJavaScriptNode(bufferSize, numberOfInputChannels, numberOfOutputChannels);`
      `}`

      `recorder.onaudioprocess = function (e) {`
        `leftchannel.push(new Float32Array(e.inputBuffer.getChannelData(0)));`

        `var outbuffer = wasm_denoise_stream_perf(e.inputBuffer.getChannelData(0));`

        `denoisedchannel.push(outbuffer);`
        `recordingLength += bufferSize;`
      `}`

      `// Recorder. Needs user permission.`
      `mediaStream.connect(recorder);`
      `recorder.connect(context.destination);`
    `},`
    `function (e) {`
      `console.error(e);`
    `});`
`});`


<p>
from the above code, it is visible that <br>
1.  The comments were written by someone on Fiverr or intentional misspelled<br>
2.  Mandates the usage of a buffer within the browser itself so this kinda buffer usage is not suitable for long calls<br>
3.  High latency periods<br>
4.  Lack of adapter.js <br>

Fixing this
