# Prerequisites
Make sure you put `import static com.engine.Engine.*` at the top for this to work
####
Also make sure you have called `engine.start();`

# Notes
The foreground will change if `g.setColor(color)` is called but not the default
####
Refer to [Reset all variables to default](https://github.com/Beastwick18/Java-Graphics-Engine/wiki/Reset-all-variables-to-default) to find out more about resetting the foreground and background to default

# Foreground
To set the foreground, put `setForeground(color);` where color is the color of the foreground
####
To set the default foreground, put `setDefaultForeground(color);` where color is the color of the default foreground

# Background
To set the background, put `setBackground(color);`
####
To set the default background, put `setDefaultBackground(color);`