# <a href="https://github.com/Nyntex/GAS-TargetLocking-Plugin/blob/main/Plugins/TargetLock/Source/TargetLock/GAS/Abilities/GASAbility_TargetLock.h">GASAbility_TargetLock</a>

This ability lets the given camera be rotated smoothly towards a target that gets chosen by the ability. <br>This ability is nothing more than a runner for the task. However, I wanted to encapsulate it in an Ability to use the task like any other ability.

## Members

 <table>
  <tr>
    <th>Publicity</th>
    <th>Type</th>
    <th>Identifier</th>
    <th>Initializer</th>
    <th>UPROPERTIES</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>Protected</td>
    <td>UGASTask_TargetLock*</td>
    <td>TargetLockTask</td>
    <td>-</td>
    <td><a href="https://benui.ca/unreal/uproperty/#blueprintreadonly">BlueprintReadOnly</a> <br> 
<a href="https://benui.ca/unreal/uproperty/#visibleanywhere">VisibleAnywhere</a><br> 
<a href="https://benui.ca/unreal/uproperty/#category">Category</a> = "Ability | Target Lock"</td>
    <td>The target lock task that is being run. Since the ability has no tick I used it to simulate the tick.
It's exposed so you can see if it's set or not. Only readable in Blueprint because it's set in the ability and shouldn't be set from outside.</td>
  </tr>
  <tr>
    <td>Public</td>
    <td>FStruct_TargetLockData</td>
    <td>TargetLockData</td>
    <td>-</td>
    <td><a href="https://benui.ca/unreal/uproperty/#blueprintreadwrite">BlueprintReadWrite</a> <br> 
<a href="https://benui.ca/unreal/uproperty/#editanywhere">EditAnywhere</a> <br> 
<a href="https://benui.ca/unreal/uproperty/#category">Category</a> = "Ability | Target Lock"</td>
    <td>A configuration struct so the task and the ability can use the same data.
This way the ability has all data exposed and only the struct must be changed in order for both the task and the ability to accept the changes.</td>
  </tr>
  <tr>
    <td>Public</td>
    <td>bool</td>
    <td>IsLockingOnTarget</td>
    <td>false</td>
    <td><a href="https://benui.ca/unreal/uproperty/#blueprintreadwrite">BlueprintReadWrite</a> <br>
 <a href="https://benui.ca/unreal/uproperty/#editanywhere">EditAnywhere</a> <br> 
<a href="https://benui.ca/unreal/uproperty/#category">Category</a> = "Ability | State"</td>
    <td>This variable is required for retriggerability of the ability. It is checked and set when the ability is tried to be run
and will either end the ability or start it when retriggered.</td>
  </tr>
</table> 


## Functions