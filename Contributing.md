# Contributing to MedReminder

We welcome contributions from the community!

## Ways to Contribute

### 1. Report Bugs
- Use GitHub Issues to report bugs
- Include browser/device information
- Provide steps to reproduce the issue

### 2. Suggest Features
- Use GitHub Discussions for feature requests
- Describe the use case
- Explain the benefits

### 3. Write Code
- Fork the repository
- Create a feature branch
- Submit a pull request

### 4. Improve Documentation
- Fix typos
- Add examples
- Translate to new languages

## Development Setup

### Prerequisites
- Node.js 18+
- npm or yarn
- Git

### Clone and Install
```bash
git clone https://github.com/mihael-lovrencic/medreminder.git
cd medreminder
npm install
```

### Run Locally
```bash
npm start
```
Opens at http://localhost:8080

### Run Tests
```bash
# Unit tests
npm run test:unit

# E2E tests
npm run test

# All tests
npm run test:all
```

### Build Android APK
```bash
npm install @capacitor/core @capacitor/cli @capacitor/android
npx cap init MedReminder com.medreminder.app --web-dir=www
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```

## Code Structure

```
medreminder/
├── index.html          # Main HTML file
├── js/
│   ├── app.js         # Main application logic
│   ├── i18n.js       # Internationalization
│   └── lang/          # Language files
├── css/
│   └── style.css     # Styles
├── www/              # Built web assets
├── android/          # Capacitor Android project
└── tests/
    ├── app.spec.js   # Playwright e2e tests
    └── app.test.js   # Jest unit tests
```

## Coding Standards

- Use meaningful variable names
- Comment complex logic
- Follow existing code style
- Test your changes

## Pull Request Process

1. Create a feature branch from `main`
2. Make your changes
3. Add/update tests
4. Ensure all tests pass
5. Submit a pull request
6. Wait for code review

## Adding Translations

To add a new language:
1. Create `js/lang/{code}.js`
2. Copy structure from existing file
3. Translate all strings
4. Add language option to HTML select

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
