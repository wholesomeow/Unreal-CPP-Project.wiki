# FPController.h file

***

Starting at the top we have the includes, which just tells the program what standard or user-defined files we want to reference (aka include) for additional functionality.

For this header, I have included several Unreal Engine specific headers.

    #include "CoreMinimal.h"
    
    #include "GameFramework/Character.h"
    #include "GameFramework/CharacterMovementComponent.h"
    #include "GameFramework/PlayerInput.h"
    
    #include "FPController.generated.h"

CoreMinimal.h is standard include for Unreal classes for typedefs for primitive C++ types, UE4 build macros, and directives to configure the compile environment one way or another.

Character.h is the include for Characters and the meshes, collisions, and standard/user-defined movement logic that separates them from Pawns. This lets me create, handle, override, and/or modify the standard options that Unreal includes for characters.

To get a little more specific, CharacterMovementComponent.h is an extension of Character.h that allows me to interact with various forms of movement logic, such as walking, falling, swimming, and custom movement logic.

The last include here is the generated header from when the project is built.

    USTRUCT()
    struct FCameraShakes {
	    GENERATED_USTRUCT_BODY()
    
	    UPROPERTY(EditInstanceOnly, meta = (ToolTip = "Idle Camera Shake"), Category = "Shakes")
    		TSubclassOf<class UCameraShakeBase> IdleShake;
   	    UPROPERTY(EditInstanceOnly, meta = (ToolTip = "Walking Camera Shake"), Category = "Shakes")
		    TSubclassOf<class UCameraShakeBase> WalkingShake;
	    UPROPERTY(EditInstanceOnly, meta = (ToolTip = "Running Camera Shake"), Category = "Shakes")
		    TSubclassOf<class UCameraShakeBase> RunningShake;
	    UPROPERTY(EditInstanceOnly, meta = (ToolTip = "Jumping Camera Shake"), Category = "Shakes")
		    TSubclassOf<class UCameraShakeBase> JumpingShake;
    };

Structs are pretty cool, in that they allow you do some pretty awesome organization AND create variables for your Unreal Characters/Pawns/etc.
It's worth noting that structs are meant to be publicly accessible, so declaring them inside of a class or another struct defeats the purpose.
This struct is for my camera shakes to give the First Person viewpoint a little life.

So, after naming the struct, I declare the properties that will be organized in this struct, the fact that I want to edit them in this instance of the character, add a ToolTip for organizations sake, and then create and add this property to a category.
After that, I create a class that is a subclass of "UCameraShakeBase" and call it IdleShake.

I repeated this for each Headbob/ambient animation I am using for the First Person view. As I add more features, I expect this to grow a little.

    USTRUCT()
    struct FFirstPersonMovementSettings {
	    GENERATED_BODY()
    
	    UPROPERTY(EditInstanceOnly, meta = (ClampMin = 1.0f, ClampMax = 10000.0f, ToolTip = "Normal Movement Speed"), Category = "Movement")
		    float WalkSpeed = 400.0f;
	    UPROPERTY(EditInstanceOnly, meta = (ClampMin = 1.0f, ClampMax = 10000.0f, ToolTip = "Crouching Movement Speed"), Category = "Movement")
		    float CrouchSpeed = 225.0f;
	    UPROPERTY(EditInstanceOnly, meta = (ClampMin = 1.0f, ClampMax = 10000.0f, ToolTip = "Running Movement Speed"), Category = "Movement")
		    float RunSpeed = 700.0f;
	    UPROPERTY(EditInstanceOnly, meta = (ClampMin = 1.0f, ClampMax = 10000.0f, ToolTip = "Jump Velocity"), Category = "Movement")
		    float JumpVelocity = 400.0f;
	    UPROPERTY(EditInstanceOnly, meta = (ClampMin = 1.0f, ClampMax = 10000.0f, ToolTip = "Crouch Transition Speed"), Category = "Movement")
		    float StandToCrouchTransitionSpeed = 10.0f;
	    UPROPERTY(EditInstanceOnly, meta = (ClampMin = 1.0f, ClampMax = 10000.0f, ToolTip = "Crouch Toggle OFF/ON"), Category = "Movement")
		    bool bToggleToCrouch = false;
    };

Another struct, this time for the Movement settings. These settings are declared in the same way as the camera shakes, just with the addition of clamps to ensure that my values don't exceed the min/max. The range I have is a little wild, but testing is testing. Looking at the values I settled on (the floats) I have a pretty good idea where the range should sit.

The StandToCrouchTransitionSpeed float is one I am VERY excited about as creating the smooth crouching via code alone was a big goal and a big achievement. This, as the float says, is the how long it will take for us to lerp between the standing height and the half height of the object.

The toggle to crouch is a good standard of practice, I feel, as there are some heathens out there that prefer to toggle crouch and giving players the option to customize that feels very AAA.

    USTRUCT()
    struct FFirstPersonCameraSettings {
	    GENERATED_BODY()

            UPROPERTY(EditInstanceOnly, DisplayName = "Yaw Sensitivity", meta = (ClampMin = 0.0f, UIMax = 100.0f, ToolTip = "Lower Values = Slower Speed"), Category = "Camera")
		    float SensitivityX = 50.0f;
            UPROPERTY(EditInstanceOnly, DisplayName = "Pitch Sensitivity", meta = (ClampMin = 0.0f, UIMax = 100.0f, ToolTip = "Lower Values = Slower Speed"), Category = "Camera")
		    float SensitivityY = 50.0f;
            UPROPERTY(EditInstanceOnly, meta = (ClampMin = 0.0f, UIMax = 100.0f, ToolTip = "Lower Values = Slower Speed"), Category = "Camera")
                float MinPitch = -90.0f;
            UPROPERTY(EditInstanceOnly, meta = (ClampMin = 0.0f, UIMax = 100.0f, ToolTip = "Lower Values = Slower Speed"), Category = "Camera")
                float MaxPitch = 90.0f;
    };

More of the same. I'm sure at this point you can read the struct and figure out whats going on. Ez Pz.

On to the Meat and Potatoes of this file.

    UCLASS()
    class FPCHARACTER_API AFPController : public ACharacter
    {
	    GENERATED_BODY()

This defines the fact that we are creating a class derived from the FPCharacter project and it's API called FPController, which is a public Character.

    public:
	    // Sets default values for this character's properties
	    AFPController();

    protected:
	    // Called when the game starts or when spawned
	    virtual void BeginPlay() override;

	    // Called every frame
	    virtual void Tick(float DeltaTime) override;

	    // Called to bind functionality to input
	    virtual void SetupPlayerInputComponent(class UInputComponent* PlayerInputComponent) override;

The comments (the //) explain most of whats going on here; It's not that difficult, but I should mention some things. The DeltaTime is the argument thats passed into the Tick function, which allows us to use DeltaTime later on.

SetupPlayerInputComponent is pretty obvious. The argument we are passing is the UInputComponenet class pointer for PlayerInputComponent. Aka, this will let us set up custom input bindings for our Actions and Axis Mappings (another cool feature) and the associated keys.

	    void Jump() override;
	    void Landed(const FHitResult& Hit) override;
	    void PossessedBy(AController* NewController) override;
	    void StartCrouch();
	    void StopCrouching();
	    void SetupInputBindings();
	    void ResetInputBindings();
	    void ResetToDefaultInputBindings();

These are the functions that I am calling in the cpp for their named functionality.
Landed, notably, has this constant FHitResult structure reference called Hit for one hit of a trace. With the context clues, that trace is for when the player has landed after jumping or falling. Currently, I call this for the former and will be using this for the latter later on.

	    void AddControllerYawInput(float Value) override;
	    void AddControllerPitchInput(float Value) override;

Back to the input bindings, these add the Pitch and Yaw of the viewport where I can map both Mouse input and Gamepad input to the mappings. Again, this is something that I could avoid and make this MKB only, but this is an easy addition and an expectation of AAA games these days.

Same for the below functions, just for Character movement.

	    void MoveForward(float AxisValue);
	    void MoveRight(float AxisValue);

	    virtual void Quit();

	    void UpdateCrouch(float DeltaTime);
	    bool IsBlockedInCrouchStance();
	    void UpdateCameraShake();

The next section to talk about is honestly more of the same as the above, being functions I am creating to call later on in the cpp to add functionality and ability to the Character, with the important distinction that the UFUNCTION provides.
The above functions, Jump, Possessed by, and so on are native Unreal functions that I can call without the UFUNCTION addition. For functions that are not native to Unreal, that is, functions that are custom, using UFUNCTION is needed to tell the engine to treat these functions like the ones above.

While we are here, lets specify what the virtual means. Virtual indicates that this function can be inherited/overridden in a derived class, which just means that the engine recognizes that this Interact function, specifically, can be called later on for sub or derived classes that inherit their base functionality from the Interact function.

Once again, this allows me greater future-proofing that will let me add features and ability to this singular Interact function. Awesome.

	    UFUNCTION()
		    virtual void Interact();
	    UFUNCTION()
		    void Run();
	    UFUNCTION()
		    void StopRunning();

Here I am creating more properties for the Character, this time for the back-end usability for myself, or others, in the future.
The VisibleDefaultsOnly argument just means that this property, SpringArmComponent, CameraComponent, etc. is only visible in the property windows for archetypes and can't be edited. Which is perfect for these because I don't want them to be. Have another person be able to change the CameraComponent to something unrelated when they don't need to do so can cause issues that are easily avoidable.

Conversely, EditAnywhere allows the opposite, as the name would indicate. Why make the Camera and Movement Settings editable, but not the components? Well this is a base controller that other player controllers can be derived from. If I can't change the Camera and Movement Settings, then this loses the use it holds as a base.

	    UPROPERTY(VisibleDefaultsOnly, Category = "Components")
		    class USpringArmComponent* SpringArmComponent;

	    UPROPERTY(VisibleDefaultsOnly, Category = "Components")
		    class UCameraComponent* CameraComponent;

	    UPROPERTY(EditInstanceOnly, meta = (ToolTip = "Enable for Custom Key Bindings"), Category = "First Person Settings")
		    bool bUseCustomKeyMappings = false;

	    UPROPERTY(EditAnywhere, meta = (ToolTip = "Adjust Camera Settings"), Category = "First Person Settings")
		    FFirstPersonCameraSettings Camera;

	    UPROPERTY(EditAnywhere, meta = (ToolTip = "Adjust Movement Settings"), Category = "First Person Settings")
		    FFirstPersonMovementSettings Movement;

	    UPROPERTY(EditAnywhere, meta = (ToolTip = "Add Custom Camera Shakes"), Category = "First Person Settings")
		    FCameraShakes CameraShakes;

	    class UInputSettings* Input{};

    private:	

	    APlayerController* PlayerController;

APlayerController denotes that this will be used by human players to control this Character in the game.

The below variables are ones that I am declaring for the math behind the smooth crouching. Here FVector is simply a float vector.
Under are some bools that are self explanatory and below that are the actual Action/AxisMappings templated arrays. These arrays will hold the actual keys and their bindings that players can set on their own.

	    float OriginalCapsuleHalfHeight{};
	    FVector OriginalCameraLocation;

	    bool bCanUnCrouch{};
	    bool bIsCrouching{};
	    bool bIsRunning{};

	    TArray<FInputActionKeyMapping> ActionMappings;
	    TArray<FInputAxisKeyMapping> AxisMappings;
    };

Next page will cover the CPP file that pulls from this header.