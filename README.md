# python-project---1
import tkinter as tk
import time

def update_time():
    current_time = time.strftime("%H:%M:%S")   # Format: 24-hour time
    label.config(text=current_time)
    label.after(1000, update_time)  # Update every 1 second

# Create window
window = tk.Tk()
window.title("Digital Clock")
window.geometry("350x150")
window.resizable(False, False)

# Create label (clock display)
label = tk.Label(window, font=("Arial", 50, "bold"), bg="black", fg="cyan")
label.pack(fill="both", expand=True)

update_time()  # Start the clock

window.mainloop()
