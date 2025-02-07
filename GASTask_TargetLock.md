# <a href="">Source</a>

# FSTRUCT_TargetLockData

This struct is used for the UGASAbility_TargetLock and the UGASTask_TargetLock to have the same data to work with. Changing this struct will therefore add the changes to both the ability and the task.

## Member

<table>
  <tr>
    <th width=5%>Publicity</th>
    <th>Type</th>
    <th width=10%>Identifier</th>
    <th>UPROPERTY</th>
    <th>Initializer</th>
    <th width=30%>Description</th>
  </tr>
  <tr>
    <td>Public</td>
    <td>float</td>
    <td>MaxAngleToTarget</td>
    <td><a href="https://benui.ca/unreal/uproperty/#editanywhere">EditAnywhere</a>,<br>
<a href="https://benui.ca/unreal/uproperty/#blueprintreadwrite">BlueprintReadWrite</a>,<br>
<a href="https://benui.ca/unreal/uenum-umeta/">meta</a>=(<a href="https://benui.ca/unreal/uproperty/#units">Units</a>="Deg")</td>
    <td>40</td>
    <td>Angle in Degrees. The angle the rotation should not overstep</td>
  </tr>
  <tr>
    <td>Public</td>
    <td>float</td>
    <td>AngleToStartLerp</td>
    <td><a href="https://benui.ca/unreal/uproperty/#editanywhere">EditAnywhere</a>,<br>
<a href="https://benui.ca/unreal/uproperty/#blueprintreadwrite">BlueprintReadWrite</a></td>
    <td>15</td>
    <td>The angle at which the camera will start to rotate back towards the target.</td>
  </tr>
  <tr>
    <td>Public</td>
    <td>float</td>
    <td>RotateSpeed</td>
    <td></td>
    <td>4</td>
    <td>Rotate Speed. 1 means it takes ~1 second to reach the desired rotation. Higher Values = Faster Rotation.
	Beware that very high values may result in overshooting because this value directly multiplies the value
	that gets added to the pitch/yaw </td>
  </tr>
  <tr>
    <td>Public</td>
    <td>float</td>
    <td>HardRotateSpeedMultiplier</td>
    <td></td>
    <td>10</td>
    <td>This ignores "RotateSpeed" by default. X < 1 makes it slower, X > 1 makes it faster.
	Beware that very high values may result in overshooting because this value directly multiplies the value
	that gets added to the pitch/yaw</td>
  </tr>
  <tr>
    <td>Public</td>
    <td>float</td>
    <td>MaxDistanceToStartTargetLock</td>
    <td></td>
    <td>1500</td>
    <td>How far away a unit is allowed to be eligible for target locking to be applied.
	This is measured in unreal units / cm.</td>
  </tr>
  <tr>
    <td>Public</td>
    <td>bool</td>
    <td>DoLineOfSightCheck</td>
    <td></td>
    <td>false</td>
    <td>Should we do a LineOfSight Check when we find our target for the first time?</td>
  </tr>
  <tr>
    <td>Public</td>
    <td>bool</td>
    <td>ContinuousLineOfSightCheck</td>
    <td></td>
    <td>false</td>
    <td>Should we continuously check if the target is still in Line of Sight?</td>
  </tr>
  <tr>
    <td>Public</td>
    <td width=22%>TArray< TSubclassOf< AActor>></td>
    <td>LockableClasses</td>
    <td></td>
    <td></td>
    <td>The classes that are allowed to be locked onto.</td>
  </tr>
  <tr>
    <td>Public</td>
    <td>TSubclassOf< AActor>></td>
    <td>TargetLockVisualizeActorClass</td>
    <td></td>
    <td></td>
    <td>The actor classes that gets spawned and attached to the target to have a visual indicator that that actor is the target of the ability.</td>
  </tr>
</table>


# UGASTask_TargetLock



<a href=""></a>