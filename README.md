Timer App in React
Objective
Build a simple timer app with start, pause, reset, and editable time functionality.

Steps:
1. State Management
Use useState to track:
time (in seconds)
isRunning (timer status)
editState (for tracking the field being edited and its value)
2. Countdown Logic
Implement a useEffect that updates the time every second when the timer is active.
3. Editable Time
Allow users to click on hours, minutes, or seconds to edit that specific part of the time.
4. Input Handling
Ensure inputs are limited to two digits (hours, minutes, seconds).
5. Controls
Provide buttons for:
Starting/pausing the timer.
Resetting the timer.