# -python-project-9
A Smart Personal Data Organizer is a software tool that helps users store, manage, and access personal information like contacts, notes, and schedules in one place. It improves organization, saves time, and ensures data security with features like search, update, and backup, making daily data management simple and efficient.
import json
import csv
import os

# ---------------- CUSTOM EXCEPTION ----------------
class InvalidDataError(Exception):
    pass

# ---------------- BASE CLASS ----------------
class Person:
    def __init__(self, name, phone, email):
        self.name = name
        self.phone = phone
        self.email = email

    def display(self):
        return f"Name: {self.name}, Phone: {self.phone}, Email: {self.email}"

# ---------------- TASK CLASS ----------------
class Task:
    def __init__(self, title, status="Pending"):
        self.title = title
        self.status = status

    def display(self):
        return f"Task: {self.title}, Status: {self.status}"

# ---------------- NOTE CLASS ----------------
class Note:
    def __init__(self, content):
        self.content = content

    def display(self):
        return f"Note: {self.content}"

# ---------------- ORGANIZER CLASS ----------------
class Organizer:
    def __init__(self):
        self.contacts = []
        self.tasks = []
        self.notes = []

    # -------- CONTACT METHODS --------
    def add_contact(self, name, phone, email):
        if not name or not phone:
            raise InvalidDataError("Name and Phone cannot be empty")
        person = Person(name, phone, email)
        self.contacts.append(person)

    def show_contacts(self):
        print("\n--- Contacts ---")
        for c in self.contacts:
            print(c.display())

    # -------- TASK METHODS --------
    def add_task(self, title):
        task = Task(title)
        self.tasks.append(task)

    def show_tasks(self):
        print("\n--- Tasks ---")
        for t in self.tasks:
            print(t.display())

    # -------- NOTE METHODS --------
    def add_note(self, content):
        note = Note(content)
        self.notes.append(note)

    def show_notes(self):
        print("\n--- Notes ---")
        for n in self.notes:
            print(n.display())

    # -------- SAVE TO JSON --------
    def save_json(self, filename="data.json"):
        try:
            data = {
                "contacts": [vars(c) for c in self.contacts],
                "tasks": [vars(t) for t in self.tasks],
                "notes": [vars(n) for n in self.notes]
            }
            with open(filename, 'w') as f:
                json.dump(data, f, indent=4)
            print("Data saved to JSON")
        except Exception as e:
            print("Error saving JSON:", e)

    # -------- LOAD FROM JSON --------
    def load_json(self, filename="data.json"):
        try:
            with open(filename, 'r') as f:
                data = json.load(f)

            for c in data.get("contacts", []):
                self.contacts.append(Person(c['name'], c['phone'], c['email']))

            for t in data.get("tasks", []):
                self.tasks.append(Task(t['title'], t['status']))

            for n in data.get("notes", []):
                self.notes.append(Note(n['content']))

            print("Data loaded from JSON")
        except FileNotFoundError:
            print("File not found")
        except Exception as e:
            print("Error loading JSON:", e)

    # -------- SAVE CONTACTS TO CSV --------
    def save_contacts_csv(self, filename="contacts.csv"):
        try:
            with open(filename, 'w', newline='') as f:
                writer = csv.writer(f)
                writer.writerow(["Name", "Phone", "Email"])
                for c in self.contacts:
                    writer.writerow([c.name, c.phone, c.email])
            print("Contacts saved to CSV")
        except Exception as e:
            print("CSV Error:", e)

# ---------------- MAIN PROGRAM ----------------
if __name__ == "__main__":
    org = Organizer()

    try:
        while True:
            print("""
1. Add Contact
2. Show Contacts
3. Add Task
4. Show Tasks
5. Add Note
6. Show Notes
7. Save to JSON
8. Load from JSON
9. Save Contacts to CSV
10. Exit
""")

            choice = int(input("Enter choice: "))

            if choice == 1:
                name = input("Name: ")
                phone = input("Phone: ")
                email = input("Email: ")
                org.add_contact(name, phone, email)

            elif choice == 2:
                org.show_contacts()

            elif choice == 3:
                title = input("Task: ")
                org.add_task(title)

            elif choice == 4:
                org.show_tasks()

            elif choice == 5:
                note = input("Note: ")
                org.add_note(note)

            elif choice == 6:
                org.show_notes()

            elif choice == 7:
                org.save_json()

            elif choice == 8:
                org.load_json()

            elif choice == 9:
                org.save_contacts_csv()

            elif choice == 10:
                print("Exiting...")
                break

            else:
                print("Invalid choice")

    except ValueError:
        print("Enter numbers only!")
    except InvalidDataError as e:
        print("Custom Error:", e)
    finally:
        print("Program ended")
