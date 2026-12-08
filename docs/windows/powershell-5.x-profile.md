
```powershell
Import-Module PSReadLine
# Powershell 5.X Profile
# Editing mode
# -----------------------------------------
Set-PSReadLineOption -EditMode Windows

# -----------------------------------------
# Syntax Highlighting Colors
# -----------------------------------------
Set-PSReadLineOption -Colors @{
    "Command"     = "Green"
    "Parameter"   = "Cyan"
    "String"      = "Yellow"
    "Operator"    = "Magenta"
    "Variable"    = "Blue"
    "Number"      = "DarkYellow"
    "Type"        = "Gray"
}

# Clear screen with Ctrl+L
Set-PSReadLineKeyHandler -Chord "Ctrl+L" -Function ClearScreen

# -----------------------------------------
# History Search with Arrow Keys
# -----------------------------------------
Set-PSReadLineKeyHandler -Key UpArrow   -Function HistorySearchBackward
Set-PSReadLineKeyHandler -Key DownArrow -Function HistorySearchForward

# -----------------------------------------
# History options
# -----------------------------------------
Set-PSReadLineOption -HistoryNoDuplicates
Set-PSReadLineOption -MaximumHistoryCount 10000
Set-PSReadLineOption -PredictionSource History
Set-PSReadLineOption -PredictionViewStyle ListView

$env:CLAUDE_CODE_USE_POWERSHELL_TOOL = "1"
```
