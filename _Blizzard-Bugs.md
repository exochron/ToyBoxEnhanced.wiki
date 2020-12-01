On this page I'd like to list some known Bugs related to the LUA-API.

## `C_ToyBox.IsToyUsable()` returns `false`
Somewhen between BFA and SL a few toys were prepared for Shadowlands. So they got their level restrictions lifted or adjusted. The API of C_ToyBox doesn't seem to know of that yet. So `C_ToyBox.IsToyUsable()` sometimes returns `false` although you can actually use the toy.
Examples:
```
print(C_ToyBox.IsToyUsable(85500))
print(C_ToyBox.IsToyUsable(95589)) -- on lower level
```
I don't know how to avoid that. This function is used a few times in TBE.

[Issue 16 on Curseforge](https://www.curseforge.com/wow/addons/toy-box-enhanced/issues/16)

## `C_ToyBox` is not fully loaded at first login
When the client initially loads the game and world, it loads a lot of database files. At least in the case of toys, they are not fully loaded during the login event. It just needs another frame to be fully loaded.
```
local test = CreateFrame("Frame")
test:RegisterEvent("PLAYER_LOGIN")
test:SetScript("OnEvent", function(self, event, arg1, arg2)
    print(event, arg1, arg2, C_ToyBox.GetNumFilteredToys()) --prints 20
    C_Timer.After(0, function()
        print('after next frame', C_ToyBox.GetNumFilteredToys()) --prints 638
    end)
end)
```
This only happens during the first character login of a fresh started game client.
Knowing that, I was able to avoid this bug.