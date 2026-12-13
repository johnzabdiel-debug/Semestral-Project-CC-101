"""
HIRAMIBOOK - Library Borrowing and Book Management System (GUI version)
Built with tkinter, which comes with Python (no installation needed).
"""

import tkinter as tk                       # Python modules (import requirement)
from tkinter import ttk, messagebox
from datetime import date

# ---------------------------------------------------------------
# DATA: list of books. Each book is a dictionary.
# ---------------------------------------------------------------
books = [
    {"title": "Noli Me Tangere", "author": "Jose Rizal", "status": "Available", "borrower": "", "date": ""},
    {"title": "El Filibusterismo", "author": "Jose Rizal", "status": "Available", "borrower": "", "date": ""},
    {"title": "Florante at Laura", "author": "Francisco Balagtas", "status": "Available", "borrower": "", "date": ""},
]


# ---------------------------------------------------------------
# HELPER FUNCTIONS
# ---------------------------------------------------------------
def find_book(title):
    """Return the book whose title matches (case-insensitive), or None."""
    for book in books:
        if book["title"].lower() == title.lower():
            return book
    return None


def refresh_table(book_list=None):
    """Show books in the table. Shows all books if no list is given."""
    if book_list is None:
        book_list = books

    for row in table.get_children():
        table.delete(row)

    number = 1
    for book in book_list:
        table.insert("", "end", values=(number, book["title"], book["author"],
                                        book["status"], book["borrower"], book["date"]))
        number += 1

    available = 0
    for book in books:
        if book["status"] == "Available":
            available += 1
    summary.config(text=f"Total: {len(books)}   |   Available: {available}   |   Borrowed: {len(books) - available}")


def clear_fields():
    title_entry.delete(0, tk.END)
    author_entry.delete(0, tk.END)
    borrower_entry.delete(0, tk.END)


def on_row_select(event):
    """Fill the title field when a row in the table is clicked."""
    selected = table.selection()
    if selected:
        values = table.item(selected[0], "values")
        title_entry.delete(0, tk.END)
        title_entry.insert(0, values[1])


# ---------------------------------------------------------------
# MAIN OPERATIONS (one function per button)
# ---------------------------------------------------------------
def add_book():
    title = title_entry.get().strip()
    author = author_entry.get().strip()

    if title == "" or author == "":
        messagebox.showerror("Error", "Title and author cannot be empty.")
    elif find_book(title) is not None:
        messagebox.showwarning("Duplicate", "Book already exists.")
    else:
        books.append({"title": title, "author": author,
                      "status": "Available", "borrower": "", "date": ""})
        messagebox.showinfo("Success", f"'{title}' was added successfully.")
        clear_fields()
        refresh_table()


def view_books():
    if len(books) == 0:
        messagebox.showinfo("View All Books", "No books yet.")
    refresh_table()


def search_book():
    keyword = title_entry.get().strip().lower()

    if keyword == "":
        messagebox.showerror("Error", "Type a title or keyword in the Title box first.")
        return

    matches = []
    for book in books:
        if keyword in book["title"].lower() or keyword in book["author"].lower():
            matches.append(book)

    if len(matches) == 0:
        messagebox.showinfo("Search", "Not found.")
    refresh_table(matches)


def borrow_book():
    title = title_entry.get().strip()
    name = borrower_entry.get().strip()

    if title == "" or name == "":
        messagebox.showerror("Error", "Enter the book title and the borrower's name.")
        return

    book = find_book(title)
    if book is None:
        messagebox.showerror("Error", "Book not found.")
    elif book["status"] == "Borrowed":
        messagebox.showwarning("Not Available", f"Book not available. Borrowed by {book['borrower']}.")
    else:
        book["status"] = "Borrowed"
        book["borrower"] = name
        book["date"] = str(date.today())
        messagebox.showinfo("Success", f"'{book['title']}' borrowed by {name} on {book['date']}.")
        clear_fields()
        refresh_table()


def return_book():
    title = title_entry.get().strip()

    if title == "":
        messagebox.showerror("Error", "Enter the book title to return.")
        return

    book = find_book(title)
    if book is None:
        messagebox.showerror("Error", "Book not found.")
    elif book["status"] == "Available":
        messagebox.showwarning("Not Borrowed", "Book was not borrowed.")
    else:
        messagebox.showinfo("Success", f"'{book['title']}' returned by {book['borrower']}.")
        book["status"] = "Available"
        book["borrower"] = ""
        book["date"] = ""
        clear_fields()
        refresh_table()


def exit_program():
    if messagebox.askyesno("Exit", "Are you sure you want to exit HIRAMIBOOK?"):
        window.destroy()


# ---------------------------------------------------------------
# WINDOW LAYOUT
# ---------------------------------------------------------------
window = tk.Tk()
window.title("HIRAMIBOOK - Library System")
window.geometry("820x560")
window.resizable(False, False)

tk.Label(window, text="HIRAMIBOOK", font=("Arial", 22, "bold")).pack(pady=(12, 0))
tk.Label(window, text="Library Borrowing and Book Management System",
         font=("Arial", 10)).pack(pady=(0, 8))

# Input fields
form = tk.Frame(window)
form.pack(pady=4)

tk.Label(form, text="Title:").grid(row=0, column=0, padx=5, pady=3, sticky="e")
title_entry = tk.Entry(form, width=28)
title_entry.grid(row=0, column=1, padx=5)

tk.Label(form, text="Author:").grid(row=0, column=2, padx=5, sticky="e")
author_entry = tk.Entry(form, width=28)
author_entry.grid(row=0, column=3, padx=5)

tk.Label(form, text="Borrower:").grid(row=1, column=0, padx=5, pady=3, sticky="e")
borrower_entry = tk.Entry(form, width=28)
borrower_entry.grid(row=1, column=1, padx=5)

# Main menu buttons
menu = tk.Frame(window)
menu.pack(pady=8)

menu_buttons = [
    ("Add Book", add_book),
    ("View All Books", view_books),
    ("Search Book", search_book),
    ("Borrow Book", borrow_book),
    ("Return Book", return_book),
    ("Exit", exit_program),
]
column = 0
for label, action in menu_buttons:
    tk.Button(menu, text=label, width=14, command=action).grid(row=0, column=column, padx=4)
    column += 1

# Book table
columns = ("No.", "Title", "Author", "Status", "Borrower", "Date")
table = ttk.Treeview(window, columns=columns, show="headings", height=13)
widths = (40, 200, 160, 90, 130, 100)
for name, width in zip(columns, widths):
    table.heading(name, text=name)
    table.column(name, width=width, anchor="w")
table.pack(padx=15, pady=5)
table.bind("<<TreeviewSelect>>", on_row_select)

summary = tk.Label(window, text="", font=("Arial", 10, "bold"))
summary.pack(pady=4)

window.protocol("WM_DELETE_WINDOW", exit_program)

refresh_table()
window.mainloop()   # keeps the program running until the user chooses Exit
