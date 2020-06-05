# Configuration & Options Service for Angular

The `ng-config` is a configuration and options service for Angular applications with flexible api and extendable config providers.

## Get Started

### Installation

npm

```shell
npm install @dagonmetric/ng-config
```

or yarn

```shell
yarn add @dagonmetric/ng-config
```

### Module Setup

The following code is a simple module setup.

```typescript
import { ConfigModule } from '@dagonmetric/ng-config';
import { HttpConfigProviderModule } from '@dagonmetric/ng-config/http-config-provider';

@NgModule({
  imports: [
    // Other module imports

    // ng-config module
    ConfigModule.init(),
    HttpConfigProviderModule.withOptions({
        endpoint: '/appsettings.json'
    })
  ]
})
export class AppModule { }
```

### Usage

```typescript
import { Component } from '@angular/core';

import { ConfigService } from '@dagonmetric/ng-config';

export class IdentityOptions {
  popupRedirectUri = ';
  automaticSilentRenew = true;
}

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html'
})
export class AppComponent {
  constructor(private readonly configService: ConfigService) {
    // Get with key
    const configValue = this.configService.getValue('key1'));
    console.log('configValue: ', configValue);

    // Get with options class
    const identityOptions = this.configService.map(IdentityOptions));
    console.log('identityOptions: ', identityOptions);

    // Change detection
    this.configService.valueChanges.subscribe(()=> {
      const lastestOptions = this.configService.map(IdentityOptions));
      console.log('lastestOptions: ', lastestOptions);
    });
  }
}
```

## More Topics

* [Configuring ConfigModule](https://github.com/DagonMetric/ng-config/wiki/ConfigModule)
* [Exploring ConfigService API](https://github.com/DagonMetric/ng-config/wiki/ConfigService)
* [Using ConfigPipe](https://github.com/DagonMetric/ng-config/wiki/ConfigPipe)
* [Using StaticConfigLoaderModule](https://github.com/DagonMetric/ng-config/wiki/StaticConfigLoaderModule)
* [Using HttpConfigLoaderModule](https://github.com/DagonMetric/ng-config/wiki/HttpConfigLoaderModule)
