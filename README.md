<p align="center">
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/headers/windows.jpg" alt="Windows 11"/>
</p>

<h1>Windows 11 Inside VirtualBox 🪟 - Task Scheduler</h1>
Task Scheduler is the Windows equivalent of cron, and this lab builds a scheduled disk cleanup task from scratch — covering the trigger that decides when it runs and the action that decides what it does. <br /> (Link Back to Main Project Contents Page is at the Bottom of this Repo)

<h2>Triggers and Actions</h2>

Every scheduled task is built from two halves:

- A **trigger** — when it should run. A time, a schedule, or an event such as logon, startup, or a specific entry appearing in the event log
- An **action** — what it should do. Run a program, run a script, send a notification

Cron in Linux does the same job with more compact syntax but only time-based triggers. Task Scheduler is more verbose to configure, but being able to trigger on system events rather than only on a clock is genuinely more capable.

<h2>Environments and Technologies Used</h2>

- Lenovo IdeaPad 5 Pro 16" AMD Ryzen 7, 16GB RAM
- Oracle VirtualBox
- Windows 11 Enterprise Evaluation
- Task Scheduler (taskschd.msc)
- Disk Cleanup (cleanmgr)

<h2>Operating Systems Used</h2>

- Local Windows 11 Home
- Windows 11 Enterprise Evaluation (Virtual Machine)

<h2>List of Prerequisites</h2>

- A working Windows 11 virtual machine
- Administrator access

<h2>Installation, Setup, Resource Setup, Executing Functions</h2>

1. Opening Task Scheduler and getting an overview of the interface.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/WINDOWS__8.-TASK-SCHEDULER__1.-Explain-Overview-of-Task-Scheduler-and-how-to-get-it-up.jpg" alt="The Task Scheduler main window"/>
</p>
<br />

2. Active tasks and upcoming ones, with their triggers shown. Windows itself runs a considerable number of scheduled tasks — worth knowing, because a machine behaving oddly at a consistent time of day is often a scheduled task rather than anything mysterious.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/WINDOWS__8.-TASK-SCHEDULER__2.-Explain-ACtive-tasks-and-future-ones%2C-with-triggers.jpg" alt="Active and upcoming scheduled tasks with their triggers"/>
</p>
<br />

3. The custom task creation menu.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/WINDOWS__8.-TASK-SCHEDULER__3.-Custom-Task-Creation-Menu.jpg" alt="Creating a custom scheduled task"/>
</p>
<br />

4. Initial configuration for the disk cleanup task — name, description, and the account it runs under. Worth naming these properly; a task called "Task1" is no help to whoever inherits the machine.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/WINDOWS__8.-TASK-SCHEDULER__4.-Starting-config-for-disk-cleanup-task.jpg" alt="Configuring the disk cleanup task"/>
</p>
<br />

5. Adding the trigger that decides when it runs.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/WINDOWS__8.-TASK-SCHEDULER__5.-Adding-a-trigger-%28explain-steps%29.jpg" alt="Adding a trigger to the scheduled task"/>
</p>
<br />

6. Adding the action — the program the task will actually run.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/WINDOWS__8.-TASK-SCHEDULER__6.-Adding-action-that-this-task-will-perform.jpg" alt="Adding an action to the scheduled task"/>
</p>
<br />

7. The completed task visible in the Task Scheduler Library alongside everything else scheduled on the machine.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/WINDOWS__8.-TASK-SCHEDULER__7.-here-we-can-see-the-task-in-the-library.jpg" alt="The completed task in the Task Scheduler Library"/>
</p>
<br />

<h2>Outcome</h2>

A scheduled maintenance task built from a trigger and an action, and an understanding of how Windows handles automation — which alongside the cron lab in the Linux section covers scheduled task management on both platforms.

<p>
LINK BACK TO THE MAIN PROJECT CONTENTS PAGE - https://github.com/wahidonchain/Windows-11-Inside-Virtualbox
</p>
