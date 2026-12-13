# VCL shutdown test for Application->DestroyComponents()

**Pending verification after reinstalling RAD Studio 13.2 (37.0).** Keep the
existing form cleanup loop until the comparison below passes.

## Why test this change?

In [Project1.cpp](../Demo/VCLSimpleDemo/Project1.cpp), the demo deletes the
forms listed by Screen after Application->Run() returns. This lets
[TForm1::~TForm1()](../Demo/VCLSimpleDemo/Unit1.cpp) call SaveProperties()
while the configuration singleton is still alive. Leaving cleanup to VCL
finalization risks accessing the singleton after C++ static destruction.

For the experiment, replace only the loop immediately after Run() so that
the end of the try block reads as follows.

```cpp
Application->Run();
// Destroy owned components while the configuration singleton is still alive.
Application->DestroyComponents();
```

Application->CreateForm() makes Application the owner of Form1.
[DestroyComponents()](https://docwiki.embarcadero.com/Libraries/Alexandria/en/System.Classes.TComponent.DestroyComponents)
destroys owned components and leaves Application itself alive. Do not delete
Application manually. Vcl.Controls.DoneControls frees it during shutdown.

The two cleanup strategies cover different objects. Application also owns
some nonvisual components in typical applications, such as data modules.
DestroyComponents() can tear these down before a form finishes saving.
Forms outside the Application ownership tree can survive the call.
Vcl.Forms.DoneApplication calls Destroying before DestroyComponents, so
the proposed call alone does not reproduce the entire VCL shutdown sequence.
Keep this experiment scoped to the VCL demo. FMX needs separate evaluation.

## First attempt on 2026-12-13

On develop at deb353b, the modified Project1.cpp compiled with bcc64x from
Studio 37.0. MSBuild failed at the ld.lld link step in Win64x Debug with
undefined symbols wmain, _aligned_free and _aligned_malloc. The cause is
unconfirmed. No runtime test was possible. An older Project1.exe was present
in the output directory and must not be used as evidence of a successful build.
The source change was reverted.

## How to resume

1. After reinstalling RAD Studio, start with the original loop. From the
   repository root in a fresh Windows Command Prompt, run the commands below.

   ```bat
   call "%ProgramFiles(x86)%\Embarcadero\Studio\37.0\bin\rsvars.bat"
   where bcc64x
   cd /d Demo\VCLSimpleDemo
   msbuild Project1.cbproj /t:Rebuild /p:Config=Debug /p:Platform=Win64x
   ```

2. Confirm that the first compiler path belongs to Studio 37.0 and MSBuild
   exits successfully. Check the timestamp of Win64x\Debug\Project1.exe.
   If the baseline fails, record the errors before evaluating the change.
3. Run the baseline with a test profile or back up the demo settings first.
   Change the selected font, move the window, close normally and reopen.
   Record the restored values and the settings written to Project1.json.
4. Apply the snippet above, rebuild with the same MSBuild command and repeat
   with a different font and window position. Check both the JSON file and
   the values restored on the next launch. SaveProperties() exceptions are
   caught in the form destructor, so a clean exit alone is insufficient.
5. In the debugger, confirm that Form1 is destroyed exactly once, that
   SaveProperties() completes before the configuration singleton is destroyed,
   and that later VCL finalization exits without access violations.

Record the build result, shutdown order and persistence results for both
runs. Before changing the general guidance in LIBRARY_DOCUMENTATION.md or
QUICK_TOUR.md, also check multiple forms, data module dependencies, forms
outside the Application ownership tree and the other supported VCL compilers.
