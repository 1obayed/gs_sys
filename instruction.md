# GreenSync System — Repository Instructions

This repository is where we organize our team's learning tasks and actual system development work. Please follow the folder structure and submission instructions so we can keep everything organized as we move forward.

## Task categories

| Category | Purpose | Example path |
| --- | --- | --- |
| `Warm-up` | Learning and preparation tasks that build the skills we need for the system. These are not direct contributions to the production system. | `Warm-up/Task-01/` |
| `HW` | Hardware development tasks directly related to our system, such as circuit design, PCB design, hardware integration and testing. | `HW/Task-01/` |
| `SW` | Software development tasks directly related to our system, such as firmware, control logic and software integration. | `SW/Task-01/` |

Each category has its own task numbering. Task numbers use two digits (`Task-01`, `Task-02`, etc.). Follow the instructions inside the relevant task folder before starting.

## Repository structure

```text
gs_sys/
├── instruction.md
├── Warm-up/
│   └── Task-01/
│       ├── instruction.md
│       └── Submissions/
│           └── <your-name>/
├── HW/
│   └── README.md
└── SW/
    └── README.md
```

## General guidelines

- Keep your work in the correct category and task folder.
- For individual warm-up tasks, submit only inside your own named folder.
- Create a separate branch for each task and open a pull request when your work is ready.
- Do not modify another member's submission or merge your own pull request without approval.
- Include relevant source files, documentation and any instructions needed to run or reproduce your work.
- Avoid uploading credentials, unnecessary build files or compiled executables.
- Hardware and software development tasks may have different submission requirements; follow their individual instructions.
