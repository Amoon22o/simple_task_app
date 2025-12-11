# Simple Tasks App – Flutter Final Project

## Overview
This project is a simple Flutter application that allows the user to create, manage, and review a list of tasks.

It was developed as the final project for a Flutter course on Coursera.

## Features
- Add new tasks from the home screen using a text field and button.
- Mark tasks as completed or not completed using a checkbox.
- View all tasks in a scrollable list with a clean card-based design.
- Navigate to a details screen to see more information about a selected task.
- Delete tasks by swiping them to the left and receive a SnackBar confirmation message.

## Technologies Used
- Flutter
- Dart
- Material Design Widgets

## App Structure
- `main.dart` contains the app entry point and route configuration.
- `HomeScreen` (stateful widget) manages the list of tasks and user interactions.
- `TaskDetailsScreen` (stateless widget) shows details and status of the selected task.
- `Task` model class represents each task with a title and completion state.

## How to Run the Project

1. Clone this repository:
   ```bash
   git clone <REPOSITORY_URL>
   cd simple_tasks_app
