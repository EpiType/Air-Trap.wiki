# Contributing & Workflow

We strictly enforce code quality and commit standards using automated scripts located in the `scripts/` directory.

## 1. The "Smart Commit"

**DO NOT uses `git commit` directly.**
We use a custom script to ensure Conventional Commits and run checks before committing.

**Usage:**
```bash
./scripts/smart-commit.sh "feat: add new physics system"
```

Reference: See [SMART_COMMIT_GUIDE.md](https://www.google.com/search?q=../SMART_COMMIT_GUIDE.md&authuser=1) for detailed rules.

## 2. Formatting & Linting
Before pushing, ensure your code complies with our coding style.

- Format Code:
```bash
./scripts/format.sh
```

Applies clang-format to all source files.

- Lint Code:
```bash
./scripts/lint.sh
```
Runs static analysis to catch potential bugs.

## 3. Adding Assets

Place new sprites in assets/sprites/.

- Animated sprites (GIFs like r-typesheet*.gif) are supported by the SpriteComponent.

- Ensure to update the Asset Manager config if necessary.

## 4. Running Tests
Unit tests are located in tests/. Always run them after modifying the Core Engine.

```bash
cd build
ctest --output-on-failure
```



