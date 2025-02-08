
This guide explains how to build the project from source.

## Prerequisites

Before building the project, ensure you have the following installed:

- **Git**: To clone the repository.
- **Node and Npm**: To install dependencies.
- **TypeScript Compiler (tsc)**: Required for compiling TypeScript.

## Steps to Build

### 1. Clone the Repository

```sh
git clone https://github.com/enfyna/fx-new-tab
cd fx-new-tab
```

### 2. Install Dependencies

Run the following command to install all required dependencies:

```sh
npm install
```

### 3. Build the Project

To compile the TypeScript code and generate the build files, run:

```sh
npm run build
```

This will generate the compiled files in the `build/` directory.

## Installing locally

After a successful build, you should find the compiled files inside the `build/` folder.

To install the extension temporarily:

1. open Firefox
2. enter "about:debugging" in the URL bar
3. click "This Firefox"
4. click "Load Temporary Add-on"
5. open "manifest.json" inside the build folder.

The extension installs and remains installed until you remove it or restart Firefox.
