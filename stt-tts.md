---
layout: post
date: "2026-12-24"
lastchange: "v011 from wilsonmar iot-tts.md to bomonike @stt-tts.md"
url: https://bomonike.github.io/stt-tts
title: "Speech to Text (STT) & Text to Speech (TTS)"
excerpt: "Make your Apple, Pi, Amazon hear and say things"
tags: [Clouds, IoT]
file: "stt-tts"
image:
# pic silver robot white skin handshake 1900x500
  feature: https://cloud.githubusercontent.com/assets/300046/14622149/306629f0-0585-11e6-961a-dc8f60dadbf6.jpg
  credit: 
  creditlink: 
comments: true
created: "2016-11-26"
---
<i>{{ page.excerpt }}</i>
{% include l18n.html %}
{% include _toc.html %}

This page describes ways to get your Apple MacOS, Pi, and Amazon to convert text to speech you hear on a speaker.

Cloud-based services such as Amazon leverage powerful servers to provide the most precise speech synthesis.

But recently, models have grown in capability such that programs can run locally on-board.

<hr />

<a id="Festival"></a>

## Apple macOS

Version 26+ of Apple's macOS (for laptops) and iPhone OS come with 
"Apple Intelligence" LLM (model) which Apple calls its on-device Foundation Models framework Models (SystemLanguageModel, LanguageModelSession).

Apple exposes the model only as a Swift framework, so there is no separate shell CLI.
Thus the script needs a small Swift helper to reach it. Speech-to-text uses Apple's on-device SFSpeechRecognizer, and replies are spoken with the say command that comes with Apple OSs.

setup-voice-assistant.sh

The sandbox blocks xcrun's cache directory (the Operation not permitted error above), 
so the compile needs to run outside it.

1. In System Settings > Apple Intelligence & Siri, turn on "Apple Intelligence".

1. In System Settings > Keyboard > Dictation, enable Dictation. Apple's English dictation pack in 

1. Run the helper's doctor check with a timeout:
   ```
   timeout 45 ./build/apple-voice-helper doctor --locale en-US; echo "exit=$?"
   ```
1. The first time running, grant permissions by clicking "Allow" to pop-up "Allow "apple-voice-helper.app".
1. Run setup
   ```
   cd $HOME/Projects/mycloud/voice-assistant
   chmod +x *.sh
   ./setup-voice-assistant.sh install
   ./setup-voice-assistant.sh run
   ```
   <pre>
    ==> Compiling the Apple speech + language model helper
    /Users/johndoe/Projects/mycloud/voice-assistant/build/apple-voice-helper.app: replacing existing signature
    ==> Checking Apple Intelligence, permissions and dictation
    OK   apple-llm: on-device model available
    OK   speech-permission: granted
    OK   mic-permission: granted
    OK   dictation: on-device en-US ready
    ==> Ready. Start talking with: ./setup-voice-assistant.sh run
   </pre>
1. Re-check Apple Intelligence, permissions and dictation:
   ```
   ./setup-voice-assistant.sh doctor
   ```
   <pre>
    OK   apple-llm: on-device model available
    OK   speech-permission: granted
    OK   mic-permission: granted
    OK   dictation: on-device en-US ready
   </pre>
1. Run one sentence from the model, spoken aloud:
   ```
   ./setup-voice-assistant.sh selftest 
   ```
   <pre>
   ==> Asking the on-device model for one sentence
   Assistant: Hello.
   </pre>
1. Run the conversation loop:
   ```
   ./setup-voice-assistant.sh run
   ```
   Response:
   <pre>
   Press Enter, then speak. Pause to send. Type q and Enter to quit.
   </pre>
1. Press Enter on keyboard once for "Listening...".
1. Say "what is the time".
   <pre>
   Assistant: I do not know the time. Is today a weekday or weekend?
   </pre>
1. If you see ">" press Enter to begin listening or press q to quit.
   <pre>
   Bye.
   </pre>
1. When you see "Listening..." speak again.

1. To cancel running, press q and Enter (rather than the more abrupt hold control and press C).
1. stop it yourself with 
   ```
   pkill -f "apple-voice-helper.app".
   ```

Variables in the shell file:
* VA_LOCALE="en-US" # Speech recognition language
* VA_VOICE="system voice" # say voice, list them with say -v '?'
* VA_SILENCE=1.2 # Seconds of quiet that end your turn
* VA_TIMEOUT=20 # Longest allowed turn, in seconds
* VA_TURNS=6 # Past exchanges sent back to the model as context



<a id="Festival"></a>

## Festival

Programs that run on-board the Pi to output voice include Festival and its derivative Flite.

Festival is written by The Centre for Speech Technology Research at the University of Edingburgh (UK).
It offers a framework for building speech synthesis systems. It offers full text to speech through a number APIs: from shell level, via a command interpreter, as a C++ library, from Java, and an Emacs editor interface. 

Festival is multi-lingual (currently British English, American English, and Spanish. Other groups work to release new languages for the system.  Festival is in the package manager for the Raspberry Pi making it very easy to install.

0. Install

   sudo apt-get install festival -y

   `-y` avoid confirmation of 19.2 MB disk space usage.

0. Identify voices from 

   https://packages.debian.org/jessie/festival-voice

   NOTE: A 16khz sample rate is clearer than 8khz,
   but require more disk space and takes up more CPU.

0. Install a voice file specifically for processing by Festival on Debian:

   sudo apt-get install festvox-rablpc16k -y

   This "British English male speaker" voice takes 9 MB.

   PROTIP: Only one voice is needed at a time.
   Save your disk space and keep what is needed, then download another when needed.

0. Send from command line:

   echo "Hello Wilson!" \| festival --tts

   NOTE: There may be some "electrical" sound behind 
   a robot talking quickly.

0. Use a Chrome browser to see the documentation
   and on-line demo:

   <a target="_blank" href="http://www.cstr.ed.ac.uk/projects/festival/">
   http://www.cstr.ed.ac.uk/projects/festival</a>

   The Firefox browser needs a plug-in to be installed.

0. Python code to invoke TTS from text in a variable and in a file:

   <pre>
import subprocess
text = '"Hello world"'
subprocess.call('echo '+text+'|festival --tts', shell=True)
&nbsp;
text = '"You are listening to text to speech synthesis using Festival package from the University Edingburg in the UK."'
filename = 'hello'
file=open(filename,'w')
file.write(text)
file.close()
subprocess.call('festival --tts '+filename, shell=True)
   <pre>


## Flite

<a target="_blank" href="http://www.festvox.org/flite">
Flite</a> (from Carnagie Mellon University) is a lighter version of Festival built specifically for embedded systems.
It runs faster than Festival because it doesn't have 
Festival's complex scripting language or phoneme handling.


## eSpeak

http://espeak.sourceforge.net/


## Amazon Polly

<a target="_blank" href="https://aws.amazon.com/polly/">
https://aws.amazon.com/polly</a>
is a service that uses advanced deep learning technologies to synthesize speech 
across 24 languages. It emits sounds using 47 lifelike human voices.

Type text, select a language and voice, then click to speech at<br />
<a target="_blank" href="https://console.aws.amazon.com/polly/home/SynthesizeSpeech">
https://console.aws.amazon.com/polly/home/SynthesizeSpeech</a>

The default English, US has more voices than other languages:

   * Ivy sounds like a young female girl
   * Justin sounds like a young male boy
   * Joey 

I like hearing British Amy, who has a more breathy voice than British Emma.

Select English \| Indian, and Raveena speaks with an Indian accent.

Edit the SSML to vary the sound or upload the whole lexicon,
which can be up to 4,000 characters and 1,000 rules.

What amazed me is that English text is <strong>translated</strong> before being spoken.

Polly is within Amazon's Artificial Intelligence services that include
Lex (to build chatbots), 
Rekognition (to ecognize objects and scenes), 
and Machine Learning.

Payment is by the number of characters converted to speech.
Sound files reused do not incur a cost.
Sounds can be saved in MP3, OGG (open source), and PCM (high definition) formats (at 8,000, 16,000, and 22,050 Hz).

Use AWS Lambda to generate pre-signed Polly URLs based on events from the AWS IoT rules engine, 
then use Device Gateway to send these URLs to your IoT devices to allow them to request lifelike speech.

<a target="_blank" href="https://portal.aws.amazon.com/gp/aws/developer/registration/index.html">
https://portal.aws.amazon.com/gp/aws/developer/registration/index.html</a>


## Others

* AT&T

* IBM Watson

   <a target="_blank" href="https://dzone.com/articles/integrating-watson-text-to-speech-into-an-android">
   https://dzone.com/articles/integrating-watson-text-to-speech-into-an-android</a>

* Google

* Microsoft

<hr />

## More on IoT #

This is one of a series on IoT:

{% include iot_links.html %}
