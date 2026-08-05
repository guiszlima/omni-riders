# Omni Theme

A JetBrains IDE theme inspired by the original Omni design, providing a dark and comfortable coding experience across JetBrains IDEs.

## Supported IDEs

* Rider
* IntelliJ IDEA
* Android Studio
* WebStorm
* PyCharm
* GoLand
* RustRover
* PhpStorm

## Installation

### Marketplace

Install directly from the JetBrains Marketplace:

```
Settings → Plugins → Marketplace
```

### Manual Installation

Build the plugin:

```
./gradlew buildPlugin
```

Then install the generated ZIP file:

```
Settings → Plugins → ⚙️ → Install Plugin from Disk...
```

Select:

```
build/distributions/Omni Theme-<version>.zip
```

Restart the IDE and select:

```
Settings → Appearance & Behavior → Appearance → Theme → Omni Theme
```

## Building

Requirements:

* Java 17+
* Gradle Wrapper

Build the plugin:

```
./gradlew buildPlugin
```

The generated plugin package will be available at:

```
build/distributions/
```
