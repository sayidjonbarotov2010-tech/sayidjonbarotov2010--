import customtkinter as ctk

ctk.set_appearance_mode("light")
ctk.set_default_color_theme("blue")

app = ctk.CTk()
app.title("Rayhona Buyurtma")
app.geometry("1200x700")

title = ctk.CTkLabel(
    app,
    text="RAYHONA BUYURTMA DASTURI",
    font=("Arial", 28, "bold")
)
title.pack(pady=20)

app.mainloop()
set_appearance_mode
