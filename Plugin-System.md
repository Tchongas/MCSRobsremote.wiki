# Overview

The program loads external .js files to make custom source handlers, add to existing ones, change colors, make more complex controls, automate things etc.

## Plugin Types

1. **Built-in Plugins**: Compiled into the app, located in `renderer/logic/handlers/plugins/`
2. **External Plugins**: User-provided `.js` files in the `plugins/` folder next to the app executable

## Directory Structure

```
app-directory/
├── MCSRobsremote.exe          # Main application
└── plugins/                   # External plugins folder
    ├── MyCustomPlugin.js      # User plugin
    └── TwitchPlugin.js        # User plugin
```

# 📋 Plugin Interface

## Required Properties

```javascript
const MyPlugin = {
  name: 'MyPlugin',                    // Unique plugin identifier
  version: '1.0.0',                   // Plugin version
  canHandle(sourceKind, sourceName, context) {
    // Return true if this plugin should handle the source
    return sourceKind === 'browser_source';
  },
  async execute(options, sourceName, displayName, context) {
    // Add custom UI elements and functionality
    // options: DOM element to append controls to
    // sourceName: Internal OBS source name
    // displayName: "User-friendly" display name
    // context: Additional data (settings, etc.)

    window.uiHelpers?.log(`Plugin Loaded`);
  }
};
```

## Optional Properties

```javascript
const MyPlugin = {
  // ... required properties ...
  
  priority() {
    return 10; // Higher numbers run first (default: 0)
  },
  
  cleanup(sourceName) {
    // Clean up when source is removed
    const elements = document.querySelectorAll(`[data-source="${sourceName}"]`);
    elements.forEach(el => el.remove());
  },
  
  onRemoteUpdate(sourceName, eventType, data) {
    // Handle real-time updates from OBS
    if (eventType === 'input-name-changed') {
      console.log(`Source renamed: ${data.newName}`);
    }
  }
};
```

# 🔌 Plugin Registration

### External Plugins

```javascript
// In plugins/MyPlugin.js
(function() {
  const MyPlugin = {
    // ... plugin definition ...
  };

  // Register with the system
  if (window.CustomHandlerPlugins) {
    window.CustomHandlerPlugins.register(MyPlugin);
  } else {
    console.warn('CustomHandlerPlugins not available');
  }
})();
```

# 🛠️ Available APIs

## OBS API Access

```javascript
// Access OBS WebSocket functions
await window.obsAPI.sources.setSettings(sourceName, { url: 'https://example.com' });
await window.obsAPI.browser.refreshNoCache(sourceName);
await window.obsAPI.scenes.change('Scene 1');
```

## UI Helper Functions

```javascript
// Log messages to console
window.uiHelpers?.log('✅ Plugin action completed');
window.uiHelpers?.log('❌ Plugin error occurred');
```

# 🔧 Plugin Management API

## Registration Functions

```javascript
// Register a plugin
window.CustomHandlerPlugins.register(myPlugin);

// Unregister a plugin
window.CustomHandlerPlugins.unregister('PluginName');

// Get all registered plugins
const plugins = window.CustomHandlerPlugins.getRegisteredPlugins();
console.log(plugins); // Array of plugin info objects
```

## Debugging Functions

```javascript
// Get built-in plugins
const builtIn = window.CustomHandlerPlugins._builtInPlugins;

// Get external plugins
const external = window.CustomHandlerPlugins._externalPlugins;

// Get all plugins combined
const all = window.CustomHandlerPlugins._allPlugins();

// Get plugin directory path
const pluginDir = window.CustomHandlerPlugins.getPluginDirectory();
```

# 🚀 Installation & Usage

## For End Users

1. **Create Plugin File**: Write your plugin in a `.js` file
2. **Place in Plugins Folder**: Put the file in the `plugins/` folder next to the app executable
3. **Restart App**: The plugin will be automatically discovered and loaded
4. **Hot Reload**: Edit the plugin file and the app will automatically reload

## For Developers

1. **Built-in Plugins**: Place in `renderer/logic/handlers/plugins/` and include in `index.html`
2. **External Plugins**: Use the external plugin system for user-installable plugins

# 🔒 Security & Sandboxing

External plugins run in a restricted environment with limited API access:

- **Allowed**: OBS API, UI helpers, DOM manipulation (restricted)
- **Blocked**: File system access, network requests, system APIs
- **Error Isolation**: Plugin failures don't crash the app

# 🐛 Debugging

## Console Logging

```javascript
// Plugin registration messages
🔌 Registered built-in plugin: TwitchPlugin v1.0.0
🔌 Registered external plugin: MyPlugin v1.0.0

// Plugin execution messages
✅ Plugin MyPlugin (external) enhanced SourceName
❌ Plugin MyPlugin failed for SourceName: Error message
```

## Debug Commands

```javascript
// List all plugins
window.CustomHandlerPlugins.getRegisteredPlugins();

// Check plugin directory
window.CustomHandlerPlugins.getPluginDirectory();

// Force reload external plugins
window.CustomHandlerPlugins.loadExternalPlugins();
```

# 📝 Best Practices

1. **Use Unique Names**: Ensure plugin names are unique to avoid conflicts
2. **Error Handling**: Wrap async operations in try-catch blocks
3. **Clean Styling**: Use consistent CSS styling with the app theme
4. **Performance**: Avoid heavy operations in `canHandle()` method
5. **Memory Management**: Clean up event listeners and DOM elements in `cleanup()`
6. **User Feedback**: Use `window.uiHelpers.log()` to provide user feedback

# 🔄 Hot Reload

The system automatically watches the `plugins/` folder for changes:

- **File Added**: Plugin is loaded automatically
- **File Modified**: App reloads to apply changes
- **File Deleted**: Plugin is unregistered

# 📋 Source Types Reference

Common OBS source types you can handle:

- `browser_source` - Browser sources (web pages, overlays)
- `media_source` - Video/audio files
- `text_gdiplus_v3` - Text sources
- `image_source` - Image files
- `window_capture` - Window capture
- `display_capture` - Display capture
- `game_capture` - Game capture
- `dshow_input` - Camera/microphone inputs
