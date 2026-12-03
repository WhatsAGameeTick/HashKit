# HashKit

A small Java desktop utility for generating hashes from text and files.

## Features

- Generate **SHA-256**, **SHA-512**, **SHA-1**, and **MD5** hashes.
- Hash text entered directly into the application.
- Hash a file using the **Open File...** button.
- Drag and drop a single file onto the application window.
- Copy all displayed hash results.
- Clear the input and results.
- Classic Windows-style interface built with Java Swing.

## Requirements

- Java 21 or newer to run the included JAR.
- Java 21 or newer to compile from source.

## Run

Download `HashKit.jar`, then run:

```bash
java -jar HashKit.jar
```

You can also double-click the JAR if `.jar` files are associated with Java on your system.

## Build from source

Open a terminal in the project directory and run:

```bash
javac HashKit.java
jar cfm HashKit.jar MANIFEST.MF HashKit.class 'HashKit$1.class'
```

Then launch it:

```bash
java -jar HashKit.jar
```

## Usage

### Hash text

1. Enter or paste text into the **Input** area.
2. Click **Calculate Hashes**.
3. The results appear in the **Hash Results** section.

### Hash a file

1. Click **Open File...** and choose a file, or drag one file onto the application window.
2. HashKit calculates all four hashes and displays the file name and size.
3. Click **Copy Results** to copy the displayed hashes.

HashKit processes files locally. File contents are not uploaded to a server.

## Hash algorithm notes

- **SHA-256** and **SHA-512** are recommended for general integrity checking.
- **SHA-1** and **MD5** are included for legacy compatibility and basic checksums. They are not suitable for security-sensitive uses because practical collision attacks exist.

Hashing is not encryption. A hash is a one-way digest, not a way to recover the original file or text.

## Project structure

```text
HashKit/
├── HashKit.java
├── HashKit.jar
├── MANIFEST.MF
├── README.md
├── LICENSE
├── .gitignore
├── .gitattributes
├── CONTRIBUTING.md
└── CHANGELOG.md
```

## License

HashKit is distributed under the MIT License. See [LICENSE](LICENSE).
