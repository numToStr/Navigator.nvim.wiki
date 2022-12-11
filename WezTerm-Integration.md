Add the following snippet to your [`configuration file`](https://wezfurlong.org/wezterm/config/files.html#configuration-files). You can change the following keybindings as you may prefer.

```lua
local function isViProcess(pane)
    return pane:get_foreground_process_name():find('n?vim') ~= nil
end

local function conditionalActivatePane(window, pane, pane_direction, vim_direction)
    if isViProcess(pane) then
        window:perform_action(
            act.Multiple({
                act.SendKey({ key = 'w', mods = 'CTRL' }),
                act.SendKey({ key = vim_direction }),
            }),
            pane
        )
    else
        window:perform_action(act.ActivatePaneDirection(pane_direction), pane)
    end
end

wezterm.on('ActivatePaneDirection-right', function(window, pane)
    conditionalActivatePane(window, pane, 'Right', 'l')
end)
wezterm.on('ActivatePaneDirection-left', function(window, pane)
    conditionalActivatePane(window, pane, 'Left', 'h')
end)
wezterm.on('ActivatePaneDirection-up', function(window, pane)
    conditionalActivatePane(window, pane, 'Up', 'k')
end)
wezterm.on('ActivatePaneDirection-down', function(window, pane)
    conditionalActivatePane(window, pane, 'Down', 'j')
end)

return {
    keys = {
        { key = 'h', mods = 'ALT', action = act.EmitEvent('ActivatePaneDirection-left') },
        { key = 'j', mods = 'ALT', action = act.EmitEvent('ActivatePaneDirection-down') },
        { key = 'k', mods = 'ALT', action = act.EmitEvent('ActivatePaneDirection-up') },
        { key = 'l', mods = 'ALT', action = act.EmitEvent('ActivatePaneDirection-right') },
    },
}
```