This tutorial will walk you through the integration process with NativeScript OpenTok with the Angular2 Advanced Seed. 

### Registering Element
You will first need to navigate inside the `nativescript` folder and open up the `app.ts` file. Inside here, you will import nativescript angular's `registerElement` class as well as register the custom `TNSOTPublisher` element that is used for the OpenTok integration.

```
import { registerElement } from 'nativescript-angular/element-registry';
registerElement('TNSOTPublisher', () => require('nativescript-opentok').TNSOTPublisher);
```

### Assigning Required Properties
Inside the component class that will be leveraging the OpenTok integration, you will need to have three properties defined and/or exposed to the view at some point:
- apiKey
- sessionId
- token

Unless you are testing OpenTok integration, you will most likely have a back-end service that handles generating and serving valid session ids and tokens for your app to use. This walk-through does not consider that integration piece and is external to this plugin. 

```
public api:string = 'INSERT_API_KEY';
public sessionId: string = 'INSERT_SESSION_ID';
public token: string = 'INSERT_TOKEN';
```

### Displaying the OpenTok Streams
Next you will need to use the publisher and subscriber elements inside of your component's view. The only main difference with Angular2 vs. the NativeScript base implementation, is the lack of the `OT:` on the element declaration and the use of Angular's two-way property binding:
```
<StackLayout #subscriber id="subscriber" width="100%" height="100%"></StackLayout>
<TNSOTPublisher #publisher id="publisher" [sessionId]="sessionId" [api]="api" [token]="token" verticalAlignment="top" horizontalAlignment="right" margin="10" width="100" height="100"></TNSOTPublisher>
```

**Note**: It is very important that you have the elements assigned with `id=subscriber` and `id=publisher` for the plugin to work correctly at this time.

---
## Having issues or questions?
Move over to the [issues](https://github.com/sean-perkins/nativescript-opentok/issues) section to open up a question request. Thank you for using NativeScript OpenTok plugin. 

