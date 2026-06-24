from tkinter import *
from PIL import Image, ImageTk
import random

animals = [
    ("Lion", "images/lion.jpg"),
    ("Tiger", "images/tiger.jpg"),
    ("Elephant", "images/elephant.jpg"),
    ("Monkey", "images/monkey.jpg")
]

score = 0

def show_animal():
    global current_animal

    current_animal = random.choice(animals)

    img = Image.open(current_animal[1])
    img = img.resize((250, 250))

    photo = ImageTk.PhotoImage(img)

    image_label.config(image=photo)
    image_label.image = photo

def check_answer(answer):
    global score

    if answer == current_animal[0]:
        score += 1
        result_label.config(text="Correct!")
    else:
        result_label.config(text="Wrong!")

    score_label.config(text="Score: " + str(score))
    show_animal()

root = Tk()
root.title("Animal Identification Game")

image_label = Label(root)
image_label.pack(pady=10)

Button(root, text="Lion",
       command=lambda: check_answer("Lion")).pack()

Button(root, text="Tiger",
       command=lambda: check_answer("Tiger")).pack()

Button(root, text="Elephant",
       command=lambda: check_answer("Elephant")).pack()

Button(root, text="Monkey",
       command=lambda: check_answer("Monkey")).pack()

result_label = Label(root, text="")
result_label.pack()

score_label = Label(root, text="Score: 0")
score_label.pack()

show_animal()

root.mainloop()
