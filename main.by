import pyttsx3
import datetime

def speak(text):
 engine=pyttsx3.init()
 engine.say(text)
 engine.runAndWait()

def wish_me():
hour=int(datetime.datetime.now().hour)
if hour<12:
speak("Good morning")
elif hour<18:
speak("Good afternoon")
else:
speak("Good evening")

wish_me()
