ROLES is the main table of custom roles. You can easily access it by writing "ROLES".

The name / key of a custom roles table should be unique

# Parameters

### color = Color()
The main color of the custom role

### dkcolor = Color()
The dark color of the custom role

### bgcolor = Color()
The background color of the custom role

### name = string
just a unique name for the script to determine

### printName = string
The text that is printed to the player, e.g. in role alert

### abbr = string
abbreviation

### shop = bool
can the role access the [C] shop ?

### team = string 
the team name: roles with same team name are working together

### moreThanOne = bool
this should always be false

### defaultEquipment = EQUIPMENT_TABLE
here you can set up your own default equipment

### visibleForTraitors = bool
other traitors can see this role / sync them with traitors / not necessary if role is in TEAM_TRAITOR

### surviveBonus = number
bonus multiplier for every survive while another player was killed

### scoreKillsMultiplier = number 
multiplier for kill of player of another team

### scoreTeamKillsMultiplier = number 
multiplier for teamkill

### preventWin = bool
set true if role can't win (maybe because of own / special win conditions)

### specialRoleFilter = bool
enables special role filtering hook: 'TTT2_SpecialRoleFilter'; be careful: this role will be excepted from receiving every role as innocent

### radarColor = Color()
color if someone is using the radar