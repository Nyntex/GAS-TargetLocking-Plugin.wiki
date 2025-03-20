# <a href="https://github.com/Nyntex/GAS-TargetLocking-Plugin/blob/main/Plugins/TargetLock/Source/TargetLock/GAS/Tasks/GASTask_TargetLock.h">Source</a>

# FSTRUCT_TargetLockData

USTRUCT Specifier: <a href="https://benui.ca/unreal/uclass/#blueprinttype">BlueprintType</a>

This struct is used for the UGASAbility_TargetLock and the UGASTask_TargetLock to have the same data to work with. Changing this struct will therefore add the changes to both the ability and the task.

## Public Member

<table>
  <tr>
    <th>Identifier</th>
    <th>UPROPERTY</th>
    <th>Initializer</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>float MaxAngleToTarget</td>
    <td><a href="https://benui.ca/unreal/uproperty/#editanywhere">EditAnywhere</a>,<br>
<a href="https://benui.ca/unreal/uproperty/#blueprintreadwrite">BlueprintReadWrite</a>,<br>
<a href="https://benui.ca/unreal/uenum-umeta/">meta</a>=(<a href="https://benui.ca/unreal/uproperty/#units">Units</a>="Deg")</td>
    <td>40</td>
    <td>Angle in Degrees. The angle the rotation should not overstep</td>
  </tr>
  <tr>
    <td>float AngleToStartLerp</td>
    <td><a href="https://benui.ca/unreal/uproperty/#editanywhere">EditAnywhere</a>,<br>
<a href="https://benui.ca/unreal/uproperty/#blueprintreadwrite">BlueprintReadWrite</a>,<br>
<a href="https://benui.ca/unreal/uenum-umeta/">meta</a>=(<a href="https://benui.ca/unreal/uproperty/#units">Units</a>="Deg")</a></td>
    <td>15</td>
    <td>The angle at which the camera will start to rotate back towards the target.</td>
  </tr>
  <tr>
    <td>float RotateSpeed</td>
    <td><a href="https://benui.ca/unreal/uproperty/#editanywhere">EditAnywhere</a>,<br>
<a href="https://benui.ca/unreal/uproperty/#blueprintreadwrite">BlueprintReadWrite</a></td>
    <td>4</td>
    <td>Rotate Speed. 1 means it takes ~1 second to reach the desired rotation. Higher Values = Faster Rotation.
	Beware that very high values may result in overshooting because this value directly multiplies the value
	that gets added to the pitch/yaw </td>
  </tr>
  <tr>
    <td>float HardRotateSpeedMultiplier</td>
    <td><a href="https://benui.ca/unreal/uproperty/#editanywhere">EditAnywhere</a>,<br>
<a href="https://benui.ca/unreal/uproperty/#blueprintreadwrite">BlueprintReadWrite</a></td>
    <td>10</td>
    <td>This ignores "RotateSpeed" by default. X < 1 makes it slower, X > 1 makes it faster.
	Beware that very high values may result in overshooting because this value directly multiplies the value
	that gets added to the pitch/yaw</td>
  </tr>
  <tr>
    <td>float MaxDistanceToStartTargetLock</td>
    <td><a href="https://benui.ca/unreal/uproperty/#editanywhere">EditAnywhere</a>,<br>
<a href="https://benui.ca/unreal/uproperty/#blueprintreadwrite">BlueprintReadWrite</a>,<br>
<a href="https://benui.ca/unreal/uenum-umeta/">meta</a>=(<a href="https://benui.ca/unreal/uproperty/#units">Units</a>="cm")</td>
    <td>1500</td>
    <td>How far away a unit is allowed to be eligible for target locking to be applied.
	This is measured in unreal units / cm.</td>
  </tr>
  <tr>
    <td>bool DoLineOfSightCheck</td>
    <td><a href="https://benui.ca/unreal/uproperty/#editanywhere">EditAnywhere</a>,<br>
<a href="https://benui.ca/unreal/uproperty/#blueprintreadwrite">BlueprintReadWrite</a></td>
    <td>false</td>
    <td>Should we do a LineOfSight Check when we find our target for the first time?</td>
  </tr>
  <tr>
    <td>bool ContinuousLineOfSightCheck</td>
    <td><a href="https://benui.ca/unreal/uproperty/#editanywhere">EditAnywhere</a>,<br>
<a href="https://benui.ca/unreal/uproperty/#blueprintreadwrite">BlueprintReadWrite</a></td>
    <td>false</td>
    <td>Should we continuously check if the target is still in Line of Sight?</td>
  </tr>
  <tr>
    <td>TArray< TSubclassOf< AActor>> LockableClasses</td>
    <td><a href="https://benui.ca/unreal/uproperty/#editanywhere">EditAnywhere</a>,<br>
<a href="https://benui.ca/unreal/uproperty/#blueprintreadwrite">BlueprintReadWrite</a></td>
    <td></td>
    <td>The classes that are allowed to be locked onto.</td>
  </tr>
  <tr>
    <td>TSubclassOf< AActor>> TargetLockVisualizeActorClass</td>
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

This is the Gameplay Ability Task that is being run by <a href="https://github.com/Nyntex/GAS-TargetLocking-Plugin/wiki/GASAbility_TargetLock">GASAbility_TargetLock</a>

## Members

<table>
  <tr>
    <th>Type</th>
    <th>Identifier</th>
    <th>UPROPERTY</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Core/Delegates/TObjectPtr?application_version=5.5">TObjectPtr</a>< 
<a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/Camera/UCameraComponent?application_version=5.5">UCameraComponent</a>></td>
    <td>CameraComponent</td>
    <td><a href="">BlueprintReadOnly</a>,<br> 
<a href="">meta</a>=(
<a href="">ExposeOnSpawn</a>="true"),<br> 
<a href="">Category</a> = "GAS | Target Locking Task"</td>
    <td>The camera that gets rotated towards the "CameraLockTarget"</td>
  </tr>
  <tr>
    <td><a href="">FStruct_TargetLockData</a></td>
    <td>Configuration</td>
    <td><a href="">EditAnywhere</a>,<br> 
<a href="">BlueprintReadWrite</a>,<br> 
<a href="">Category</a> = "GAS | Target Locking Task"</td>
    <td>The config of the task. This has all information and is created by abilities and used as simple way to transfer the information.</td>
  </tr>
  <tr>
    <td><a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Core/Delegates/TObjectPtr?application_version=5.5">TObjectPtr</a>< 
<a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/BlueprintAPI/Actor?application_version=5.5">AActor</a>></td>
    <td>CameraLockTarget</td>
    <td><a href="">VisibleAnywhere</a>,<br> 
<a href="">BlueprintReadWrite</a>,<br> 
<a href="">Category</a> = "GAS | Target Locking Task"</td>
    <td>The target we want to keep in the center of the camera.</td>
  </tr>
  <tr>
    <td>AActor*</td>
    <td>TargetLockVisualizeActor</td>
    <td><a href="">BlueprintReadWrite</a>,<br> 
<a href="">EditAnywhere</a>,<br> 
<a href="">Category</a> = "Ability | Target Lock"</td>
    <td>The spawned actor that may get spawned as a visual guideline for what target is currently targeted</td>
  </tr>
</table>

## Methods

<table>
  <tr>
    <th>Type</th>
    <th>Name</th>
    <th>UFUNCTION</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>public<br> static<br> UGASTask_TargetLock*</td>
    <td>StartTargetLock(<br>
        UGameplayAbility* OwningAbility,<br>
        FName TaskInstanceName,<br>
        FStruct_TargetLockData TaskData,<br>
        AActor* OptionalOwningActor = nullptr,<br>
        UCameraComponent* OptionalCamera= nullptr) </td>
    <td>
BlueprintCallable,<br> 
Category = "Ability|Tasks",<br> 
meta = (<br>
HidePin = "OwningAbility",<br>
DefaultToSelf = "OwningAbility",<br> 
BlueprintInternalUseOnly = "True")</td>
    <td>Static creation of task</td>
  </tr>
  <tr>
    <td>protected<br> void</td>
    <td>SetupTargetLock(<br>UCameraComponent* OptionalCam = nullptr,<br> AActor* OptionalOwner = nullptr)</td>
    <td>-</td>
    <td>Setup the data for the target lock. Tries to find the owning cam if "OptionalCam" is null. Uses the owner of the ability if "OptionalOwner" is null. Tries to find a target who is of type "Configuration.LockableClass".</td>
  </tr>
  <tr>
    <td>protected<br> void</td>
    <td>LerpTargetLocked(<br>double DeltaTime)</td>
    <td>-</td>
    <td>Rotates the camera towards the required rotation. Uses DeltaTime for smoothness.</td>
  </tr>
  <tr>
    <td>protected <br>bool</td>
    <td>IsLockingOnTarget()</td>
    <td>BlueprintCallable,<br> Category = "GAS | Target Locking Task"</td>
    <td>Returns true if locking onto a target</td>
  </tr>
</table>