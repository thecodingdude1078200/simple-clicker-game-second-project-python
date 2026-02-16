# simple-clicker-game-second-project-python
I have created a simple, yet working clicker game by using Tkinter. This game will hopeful help me learn more of what Tkinter and Python is capable of. Thanks.

import tkinter as tk

count = 0
def click():
    global count
    count = count + 1
    label.config(text=(f"clicks: {count}"))



root = tk.Tk()
root.geometry("100x100")
label = tk.Label(root, text=f"clicks: {count}")
label.pack()

button = tk.Button(root, text="Click Me!", command=click)

button.pack()
root.mainloop()
