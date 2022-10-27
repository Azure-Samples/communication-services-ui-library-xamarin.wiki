Android

Issue 1: Failed resolution of: Lcom/microsoft/device/dualscreen/layout/ScreenHelper;

Fix: add below section to `CommunicationCallingXamarinSampleApp/CommunicationCallingXamarinSampleApp.Android`?
```
    <AndroidAarLibrary Include="aar\dualscreen-layout-1.0.0-alpha01.aar">
      <AndroidSkipResourceProcessing></AndroidSkipResourceProcessing>
    </AndroidAarLibrary>
```

add  attached .aar in `CommunicationCallingXamarinSampleApp/CommunicationCallingXamarinSampleApp.Android/aar`
[dualscreen-layout-1.0.0-alpha01.aar.zip](https://github.com/Azure-Samples/communication-services-ui-library-xamarin/files/9769072/dualscreen-layout-1.0.0-alpha01.aar.zip) (unzip)
```