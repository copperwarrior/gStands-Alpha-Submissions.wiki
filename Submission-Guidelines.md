[[_TOC_]]

# Overview
This page goes over the various rules and requirements for submissions to the gStands repository. Any submissions that violate these rules are subject to being rejected.

Swiped most of these guidelines from the Space Combat 2: CE gitlab :gtrolling:
   
## Automatic Issue Closing
When submitting a commit or a Merge Request, you may automatically close an issue by using specific syntax in the Commit or Merge message body. This makes cleanup a lot easier for everyone if your target issue is tagged upon merge. To do this, you must simply put something like the following in the Merge Request submission body: `Fixes #1337`. Upon acceptance of the Merge Request, the issue will be auto-closed as fixed.

Keywords that can be used:
* Close, Closes, Closed, Closing, close, closes, closed, closing
* Fix, Fixes, Fixed, Fixing, fix, fixes, fixed, fixing
* Resolve, Resolves, Resolved, Resolving, resolve, resolves, resolved, resolving
* Implement, Implements, Implemented, Implementing, implement, implements, implemented, implementing

For complete usage and more advanced tips, see [Gitlab's AutoClose Documentation](https://docs.gitlab.com/ee/user/project/issues/automatic_issue_closing.html).

## Code Formatting
1. **Tab Indentation**, not spaces.
1. Follow the standard Lua syntax and formatting, avoid GarryLua specific additions. For instance:
    - Instead of `if(!variable && variable2 != 0) then DoThing() end`, use `if not variable and variable2 ~= 0 then doThing() end`
    - Use of `continue` when necessary is allowed, despite being GarryLua specific.
1. Local variables and functions use `camelCaseFormatting`; public functions and members use `PascalCaseFormatting()`.
1. Add whitespace between arguments, *especially* if the function call/definition is 4+ arguments long.
    - Instead of `doThing(ply,target,VectorRand(),Angle(200,0,-5))`, use `doThing(ply, target, VectorRand(), Angle(200, 0, -5))`
1. Comment your code! If it isn't 100% apparent as to what your code block is doing, it needs a comment! And no, this *DOES NOT* mean to put comments saying `--Set X to 1` followed immediately by `x = 1`.
1. Make sure your indentation makes sense! If your `end`s don't align with your `if` or `for` block starts, your code will fail during Code Review.
1. Avoid obfuscated variable names like the plague. Variable names can be decently long, so avoid one to two letter variable names or names that just don't make any sense.
1. Space out your function blocks so one can easily track where functions start and end at a glance.

## Example Code
Below is an example of what is considered "Passable Code" according to these guidelines. This author will attempt to cram as many examples into the code block as possible, as long as it doesn't make searching the block for a specific example impossible. For any further questions about formatting, bug Copper gStands.

```lua
--- ## Example Module.
-- This is a multi-sentence description describing this Example. In
-- it, there are multiple examples of what could be described as
-- "Passable" code.
-- @module ExampleModule


--- A Publically Accessible Table of Settings.
ENT.SettingsTable = {
	AppleCount = 5,
	Comparison = "Oranges",
	BoolValue = true
}

--- A pile of default members.
-- Note that tab alignment of default values is only required if you're doing
-- it across the entire block, otherwise it's just recommended for readability.
ENT.Radius =		150
ENT.Spellcheck = 	false
ENT.Player = 		FindPlayerByName("garry :D")


--- Provides an example of what this function does, in one sentence.
function ENT:Example1(variableName)
	if not variableName then return end --Inline statements are fine!
	
	--Simple If conditionals should look like this
	if variableName == "Bep" then
		return 1
	end
	
	--Cascading if-thens should look like this
	if variableName == "Bip" then
		return 2
	
	--Second conditional branch comment with a not-equals
	elseif variableName ~= "Bop" then
		return 3
		
	--Final condition
	else
		return 0
	end
end

--- Provides an example of white-spacing between functions.
-- Additional note on this function's usage.
function ENT:Example2(trigger, haystack)
	--Ternary functions are in-line conditional returns, they look funny but are useful for quick This Or That returns
	local out = trigger and trueReturn or falseReturn
	
	--A for-loop example
	for key, needle in pairs(haystack) do
		if needle == out then
			break
		end
	end
	
	--Setup and return
	MultiArgumentFunction(trigger, out, Vector(255, 0, 8), false) --Always space out arguments/parameters
	return out
end
```