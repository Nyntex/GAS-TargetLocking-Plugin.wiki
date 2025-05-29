# <a href="https://github.com/Nyntex/GAS-TargetLocking-Plugin/blob/main/Plugins/TargetLock/Source/TargetLock/GAS/Tasks/GASTask_EndingAbilityTask.h">Source</a>

Inherits: <a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/GameplayAbilities/Abilities/Tasks/UAbilityTask?application_version=5.5">UAbilityTask<a> <br>
UCLASS Specifier: <a href="https://benui.ca/unreal/uclass/#blueprintable">Blueprintable</a>, 
<a href="https://benui.ca/unreal/uclass/#blueprinttype">BlueprintType</a>, 
<a href="https://benui.ca/unreal/uproperty/#category">Category</a>="GAS|Tasks" <br>

A parent class for ability tasks that should implement the dynamic multicast of FOnTaskEndedSignature to bind to as well as implementing the StopTask method.

<a href=""></a>

## Members
<table width= 100%>
  <tr>
    <th>Publicity</th>
    <th>Type</th>
    <th>Identifier</th>
    <th>UPROPERTY</th>
    <th>Initialiazer</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>Public</td>
    <td>FOnTaskEndedSignature</td>
    <td>OnTaskEnded</td>
    <td><a href="https://benui.ca/unreal/uproperty/#blueprintassignable">BlueprintAssignable</a></td>
    <td></td>
    <td>The delegate that gets broadcasted when the task is stopped or ends itself.</td>
  </tr>
</table>

## Functions
<table>
  <tr>
    <th>Publicity</th>
    <th>Type</th>
    <th>Identifier</th>
    <th>UFUNCTION</th>
    <th>Parameter</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>Public</td>
    <td>void</td>
    <td>StopTask</td>
    <td><a href="https://benui.ca/unreal/ufunction/#blueprintnativeevent">BlueprintNativeEvent</a>, <br>
<a href="https://benui.ca/unreal/uproperty/#blueprintcallable">BlueprintCallable</a>, <br>
<a href="https://benui.ca/unreal/uproperty/#category">Category</a> = "GAS | Tasks"</td>
    <td> </td>
    <td>The function that gets called to stop the task and broadcast the delegate.</td>
  </tr>
</table>