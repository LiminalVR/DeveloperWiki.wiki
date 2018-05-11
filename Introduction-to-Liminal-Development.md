### What is Liminal?

Liminal is a platform allowing users to try a variety of virtual reality experiences created by developers from around the world. The platform consists of four main parts:
- **_Liminal App_** - The app that users install on their VR devices. The app helps users find and run _Experiences_
- **_Experiences_** - Self contained experiences that users can launch from within the _Liminal App_
- **_Liminal SDK_** - A Unity Plugin containing some core functionality and tools to help developers to build _Experiences_
- **_Liminal API_** - The back end for the platform. Developers can upload their _Experiences_ to the API. Users of the _Liminal App_ can then find and download them from within the _Liminal App_

### Supported Platforms

Liminal supports multiple VR platforms. We currently support GearVR (including Oculus Go) and Google Daydream, and intend to announce support for new platforms in the future. The _Liminal SDK_ allows Developers to easily build a single _Experience_ that will work across all of these platforms, without having to worry about differences between input controllers and camera setup.

### Development

_Experiences_ are created using the [Unity](http://unity3d.com) game engine. Development of an _Experience_ is very similar to a standalone Unity application. Most art assets and scripts that work with Unity will work just fine with the Liminal SDK, [though there are a few restrictions](https://github.com/LiminalVR/DeveloperWiki/wiki/Requirements-&-Optimisation). During development, the Unity project can be run from the Unity Editor in the normal way. When you are ready to share your _Experience_ with other users, the tools in the _Liminal SDK_ allow you to package your scene into a _.limapp_ file that can be uploaded to the _Liminal API_.

