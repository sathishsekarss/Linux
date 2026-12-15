1. !! to rerun the last command (handy with sudo) 
1. "Ctrl + R" → Search command history instantly.
1. To create directories recursively in Linux, the standard and most effective method is using the mkdir -p (or --parents) command, which automatically generates all missing parent folders in a single step without throwing an error if they already exist.
```
Eg:
1. mkdir -p logs/2026/month_{01..12}

prints from month 1 to 12.

2. mkdir -p app/{src,tests,docs}/{unit,integration}

app/
├── docs/
│   ├── integration/
│   └── unit/
├── src/
│   ├── integration/
│   └── unit/
└── tests/
    ├── integration/
    └── unit/
```
1. Use "cd -" to jump to previous directory.
1. Clear the screen: Use Ctrl + L or reset if weird characters mess up your terminal display.
