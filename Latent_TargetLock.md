# <a href="https://github.com/Nyntex/GAS-TargetLocking-Plugin/blob/main/Plugins/TargetLock/Source/TargetLock/LatentActions/Latent_TargetLock.h">Source</a>

## ULatent_TargetLock

Inherits: <a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/Kismet/UBlueprintFunctionLibrary?application_version=5.5">UBlueprintFunctionLibrary</a>

Since this is a latent action I require this static function to run it. This class is just to initialize the FLatentTargetLock and register it to the LatentActionManager.

### Public Function

<table>
  <tr>
    <th>Type</th>
    <th>Identifier</th>
    <th width=300>UFUNCTION</th>
    <th width=400>Parameter</th>
    <th witdh=10%>Description</th>
  </tr>
  <tr>
    <td>static void</td>
    <td>LatentTargetLock</td>
    <td><a href="">BlueprintCallable</a>,<br>
<a href="">meta</a>,<br>
<a href="">WorldContext</a>="WorldContext",<br> 
<a href="">Latent</a>,<br>
<a href="">LatentInfo</a>="LatentInfo",<br>
<a href="">ExpandEnumAsExecs</a>="InputPins,OutputPins",<br>
<a href="">Category</a>="Latent | TargetLock"</td>
    <td><a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/CoreUObject/UObject/UObject?application_version=5.5">UObject</a>* WorldContext,<br>
<a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/Engine/FLatentActionInfo?application_version=5.5">FLatentActionInfo</a> LatentInfo,<br>
ETargetLockInputPins InputPins,<br>
ETargetLockOutputPins& OutputPins,<br>
<a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/Camera/UCameraComponent?application_version=5.5">UCameraComponent</a>* CameraComponent,<br>
<a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/uLangCore/uLang/Common/Containers/TArray?application_version=5.5">TArray</a>< <a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/typed-object-pointer-properties-in-unreal-engine?application_version=5.5">TSubclassOf</a>< <a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/GameFramework/AActor/__ctor?application_version=5.5">AActor</a>>> LockableClasses,<br>
<a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/GameFramework/AActor/__ctor?application_version=5.5">AActor</a>* LockTarget = nullptr,<br>
float MaxAngleToTarget = 40,<br>
float AngleToStartLerp = 15,<br>
float RotateSpeed = 4,<br>
float HardRotateSpeedMultiplier = 10,<br>
float MaxDistanceToStartTargetLock = 1500</a>,<br>
bool DoLineOfSightCheck = false,<br>
bool ContinuousLineOfSightCheck = false</td>
    <td>This sets up the FLatentTargetLock and registers it to the LatentActionManager, or cancels it if it's meant to be canceled.</td>
  </tr>
</table>


## FLatentTargetLock

Inherits: <a href="">FPendingLatentAction</a>

This is the actual latent action handling camera rotation