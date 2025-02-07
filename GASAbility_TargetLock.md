# <a href="https://github.com/Nyntex/GAS-TargetLocking-Plugin/blob/main/Plugins/TargetLock/Source/TargetLock/GAS/Abilities/GASAbility_TargetLock.h">Source</a>

Inherits: <a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/GameplayAbilities/Abilities/UGameplayAbility/__ctor">UGameplayAbility</a> <br>
UCLASS Specifier: <a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/GameplayAbilities/Abilities/UGameplayAbility/__ctor">Abstract</a> <br>
The constructor initializes the ability to be instanced per actor, not replicating and being retriggerable. <br><br>
This ability lets the given camera be rotated smoothly towards a target that gets chosen by the ability. <br>This ability is nothing more than a runner for the task. However, I wanted to encapsulate it in an Ability to use the task like any other ability.

## Members

 <table>
  <tr>
    <th>Publicity</th>
    <th>Type</th>
    <th>Identifier</th>
    <th>Initializer</th>
    <th width=22%>UPROPERTY</th>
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


## Protected Functions
<table>
  <tr>
    <th>Type</th>
    <th>Identifier</th>
    <th>Parameter</th>
    <th width=30%>Description</th>
  </tr>
  <tr>
    <td>virtual bool<br>const override</td>
    <td>CanActivateAbility</td>
    <td>const <a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/GameplayAbilities/FGameplayEffectSpecHandle">FGameplayAbilitySpecHandle</a> Handle,<br>
const <a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/GameplayAbilities/Abilities/FGameplayAbilityActorInfo?application_version=5.5">FGameplayAbilityActorInfo</a>* ActorInfo,<br>
const <a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/GameplayTags/FGameplayTagContainer?application_version=5.5">FGameplayTagContainer</a>* SourceTags,<br>
const <a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/GameplayTags/FGameplayTagContainer?application_version=5.5">FGameplayTagContainer</a>* TargetTags,<br>
<a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/GameplayTags/FGameplayTagContainer?application_version=5.5"> FGameplayTagContainer</a>* OptionalRelevantTags</td>
    <td>Gets called when the ability is tried to be activated. This is the place where any checks for resources from attributes would take place but this ability does not consume any resources so it will always return true.</td>
  </tr>
  <tr>
    <td>virtual void<br>override</td>
    <td>ActivateAbility</td>
    <td>const <a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/GameplayAbilities/FGameplayAbilitySpecHandle?application_version=5.5">FGameplayAbilitySpecHandle</a> Handle,<br>
const <a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/GameplayAbilities/Abilities/FGameplayAbilityActorInfo?application_version=5.5">FGameplayAbilityActorInfo</a>* ActorInfo,<br>
const <a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/GameplayAbilities/FGameplayAbilityActivationInfo?application_version=5.5">FGameplayAbilityActivationInfo</a> ActivationInfo,<br>
const <a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/GameplayAbilities/Abilities/FGameplayEventData?application_version=5.5">FGameplayEventData</a>* TriggerEventData</td>
    <td>This actually runs the ability. If the ability was active before the task will get canceled and the Ability gets ended instead.</td>
  </tr>
  <tr>
    <td>void</td>
    <td>OnTaskEnded</td>
    <td></td>
    <td>This gets called when the task ends itself. This happens for example when the line of sight check fails or the target leaves the effective range.</td>
  </tr>
</table>