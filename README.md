
<H3>NAME : Logesh.N.A</H3>
<H3>REGISTER NO. 212223240078</H3>
<H3>EX. NO.10</H3>
<H3>DATE : 27/08/2026</H3>
<H1 ALIGN =CENTER>Implementation of Speech Recognition</H1>
<H3>Aim:</H3> 
 To implement the conversion of live speech to text.<BR>
<h3>Algorithm:</h3>
Step 1: Import the speech_recognition library<Br>
Step 2: Initialize the Recognizer<Br>
Step 3: Create an instance of the Recognizer class, which will be used for recognizing speech.<Br>
Step 4: Set the duration for audio capture<Br>
Step 5: Define a variable to specify the duration (in seconds) for which the program will capture audio from the microphone.<Br>
Step 6: Display a message in the console to prompt the user to speak.<Br>
Step 7: Capture audio from the default microphone<Br>
Step 9: Use the default microphone as the audio source.<Br>
Step 10: Record audio for the specified duration using the Recognizer instance.<Br>
Step 11: Perform speech recognition with exceptional handling:<Br>
•	Attempt to recognize speech from the captured audio using the Google Speech Recognition service.<Br>
•	If successful, print the recognized text.<Br>
•	Handle specific exceptions: If the recognition result is unknown or if there is an issue with the request to the Google Speech Recognition service, print corresponding error messages.<Br>
•	A generic exception block captures any other unexpected errors.<Br>
<H3>Program:</H3>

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

<H3> Output:</H3>

<img width="980" height="69" alt="image" src="https://github.com/user-attachments/assets/93594e06-12ea-4225-97d3-a1f318c49e7b" />


<H3> Result:</H3>

Thus, The implementation of speech recognition is executed successfully.
