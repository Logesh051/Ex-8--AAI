<H3>NAME : Logesh.N.A</H3>
<H3>REGISTER NO. 212223240078</H3>
<H3>EX. NO.10</H3>
<H3>DATE : 27/08/2026</H3>
<H1 ALIGN =CENTER>Implementation of Speech Recognition</H1>

## Aim

To convert speech from an audio file into text using Python.

## Procedure

1. Import the `speech_recognition` library.
2. Create a speech recognizer.
3. Open the audio file `split.wav`.
4. Read the audio from the file.
5. Send the audio to Google Speech Recognition.
6. Display the recognized text.
7. Handle errors if the file is missing, speech is unclear or the service is unavailable.

## Working

The program reads speech from the `split.wav` audio file and sends it to Google Speech Recognition. The recognized words are printed as text.

## Program

```python
import speech_recognition as sr

r = sr.Recognizer()

try:
    with sr.AudioFile("split.wav") as source:
        audio = r.record(source)

    text = r.recognize_google(audio)
    print("Recognized Speech:", text)

except FileNotFoundError:
    print("Audio file not found.")

except sr.UnknownValueError:
    print("Speech could not be understood.")

except sr.RequestError:
    print("Speech recognition service unavailable.")
```

## Output

![Program Output](https://github.com/user-attachments/assets/93594e06-12ea-4225-97d3-a1f318c49e7b)

## Result

Thus, speech recognition was implemented successfully to convert the audio file into text.
