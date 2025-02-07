# <a href="https://github.com/Nyntex/GAS-TargetLocking-Plugin/blob/main/Plugins/TargetLock/Source/TargetLock/GAS/Tasks/GASTask_TargetLock.h">Source</a>

# FSTRUCT_TargetLockData

USTRUCT Specifier: <a href="https://benui.ca/unreal/uclass/#blueprinttype">BlueprintType</a>

This struct is used for the UGASAbility_TargetLock and the UGASTask_TargetLock to have the same data to work with. Changing this struct will therefore add the changes to both the ability and the task.

## Public Member

<table>
  <tr>
    <th>Type</th>
    <th>Identifier</th>
    <th>UPROPERTY</th>
    <th>Initializer</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>float</td>
    <td>MaxAngleToTarget</td>
    <td><a href="https://benui.ca/unreal/uproperty/#editanywhere">EditAnywhere</a>,<br>
<a href="https://benui.ca/unreal/uproperty/#blueprintreadwrite">BlueprintReadWrite</a>,<br>
<a href="https://benui.ca/unreal/uenum-umeta/">meta</a>=(<a href="https://benui.ca/unreal/uproperty/#units">Units</a>="Deg")</td>
    <td>40</td>
    <td>Angle in Degrees. The angle the rotation should not overstep</td>
  </tr>
  <tr>
    <td>float</td>
    <td>AngleToStartLerp</td>
    <td><a href="https://benui.ca/unreal/uproperty/#editanywhere">EditAnywhere</a>,<br>
<a href="https://benui.ca/unreal/uproperty/#blueprintreadwrite">BlueprintReadWrite</a>,<br>
<a href="https://benui.ca/unreal/uenum-umeta/">meta</a>=(<a href="https://benui.ca/unreal/uproperty/#units">Units</a>="Deg")</a></td>
    <td>15</td>
    <td>The angle at which the camera will start to rotate back towards the target.</td>
  </tr>
  <tr>
    <td>float</td>
    <td>RotateSpeed</td>
    <td><a href="https://benui.ca/unreal/uproperty/#editanywhere">EditAnywhere</a>,<br>
<a href="https://benui.ca/unreal/uproperty/#blueprintreadwrite">BlueprintReadWrite</a></td>
    <td>4</td>
    <td>Rotate Speed. 1 means it takes ~1 second to reach the desired rotation. Higher Values = Faster Rotation.
	Beware that very high values may result in overshooting because this value directly multiplies the value
	that gets added to the pitch/yaw </td>
  </tr>
  <tr>
    <td>float</td>
    <td>HardRotateSpeedMultiplier</td>
    <td><a href="https://benui.ca/unreal/uproperty/#editanywhere">EditAnywhere</a>,<br>
<a href="https://benui.ca/unreal/uproperty/#blueprintreadwrite">BlueprintReadWrite</a></td>
    <td>10</td>
    <td>This ignores "RotateSpeed" by default. X < 1 makes it slower, X > 1 makes it faster.
	Beware that very high values may result in overshooting because this value directly multiplies the value
	that gets added to the pitch/yaw</td>
  </tr>
  <tr>
    <td>float</td>
    <td>MaxDistanceToStartTargetLock</td>
    <td><a href="https://benui.ca/unreal/uproperty/#editanywhere">EditAnywhere</a>,<br>
<a href="https://benui.ca/unreal/uproperty/#blueprintreadwrite">BlueprintReadWrite</a>,<br>
<a href="https://benui.ca/unreal/uenum-umeta/">meta</a>=(<a href="https://benui.ca/unreal/uproperty/#units">Units</a>="cm")</td>
    <td>1500</td>
    <td>How far away a unit is allowed to be eligible for target locking to be applied.
	This is measured in unreal units / cm.</td>
  </tr>
  <tr>
    <td>bool</td>
    <td>DoLineOfSightCheck</td>
    <td><a href="https://benui.ca/unreal/uproperty/#editanywhere">EditAnywhere</a>,<br>
<a href="https://benui.ca/unreal/uproperty/#blueprintreadwrite">BlueprintReadWrite</a></td>
    <td>false</td>
    <td>Should we do a LineOfSight Check when we find our target for the first time?</td>
  </tr>
  <tr>
    <td>bool</td>
    <td>ContinuousLineOfSightCheck</td>
    <td><a href="https://benui.ca/unreal/uproperty/#editanywhere">EditAnywhere</a>,<br>
<a href="https://benui.ca/unreal/uproperty/#blueprintreadwrite">BlueprintReadWrite</a></td>
    <td>false</td>
    <td>Should we continuously check if the target is still in Line of Sight?</td>
  </tr>
  <tr>
    <td>TArray< TSubclassOf< AActor>></td>
    <td>LockableClasses</td>
    <td><a href="https://benui.ca/unreal/uproperty/#editanywhere">EditAnywhere</a>,<br>
<a href="https://benui.ca/unreal/uproperty/#blueprintreadwrite">BlueprintReadWrite</a></td>
    <td></td>
    <td>The classes that are allowed to be locked onto.</td>
  </tr>
  <tr>
    <td>TSubclassOf< AActor>></td>
    <td>TargetLockVisualizeActorClass</td>
    <td><a href="https://benui.ca/unreal/uproperty/#editanywhere">EditAnywhere</a>,<br>
<a href="https://benui.ca/unreal/uproperty/#blueprintreadwrite">BlueprintReadWrite</a></td>
    <td></td>
    <td>The actor classes that gets spawned and attached to the target to have a visual indicator that that actor is the target of the ability.</td>
  </tr>
</table>


# UGASTask_TargetLock

Inherits: <a href="https://github.com/Nyntex/GAS-TargetLocking-Plugin/wiki/GASTask_EndingAbilityTask">UGASTask_EndingAbilityTask</a><br>
UCLASS Specifier: 
<a href="https://benui.ca/unreal/uclass/#blueprintable">Blueprintable</a>, 
<a href="https://benui.ca/unreal/uclass/#blueprinttype">BlueprintType</a>, 
<a href="https://benui.ca/unreal/uproperty/#category">Category</a>="GAS|Tasks"
