# AirBnB Clone - The Console

## Project Description

This project is the first phase of an **AirBnB clone** built in Python. It establishes the object model, JSON serialization/deserialization storage engine, unit tests, and a custom command-line interpreter (`console.py`) used to create, inspect, update, and delete application objects (`BaseModel`, `User`, `State`, `City`, `Amenity`, `Place`, and `Review`).

## Command Interpreter

The command interpreter acts as an interactive shell (and non-interactive command runner) for managing data objects and testing storage persistence before adding a web framework, database, or REST API.

### How to Start It

From the root of the repository, run `console.py`:

* **Interactive mode:**
  ```bash
  ./console.py
