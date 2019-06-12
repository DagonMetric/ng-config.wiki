# Configuration Service for Angular

The `ng-config` is a configuration service for Angular applications with flexible and extendable config loaders.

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

### Module Setup (app.module.ts)

The following code is a simple module setup.

```typescript
import { ConfigModule } from '@dagonmetric/ng-config';
import { HttpConfigLoaderModule } from '@dagonmetric/ng-config/http-loader';

@NgModule({
  imports: [
    // Other module imports

    // ng-config module
    ConfigModule.init(),
    HttpConfigLoaderModule.withOptions({
        endpoint: '/appsettings.json'
    })
  ]
})
export class AppModule { }
```

### Usage (app.component.ts)

```typescript
import { Component } from '@angular/core';

import { ConfigService } from '@dagonmetric/ng-config';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html'
})
export class AppComponent {
  constructor(private readonly _configService: ConfigService) {
    const configValue = this._configService.getValue<string>('key1'));
  }
}
```

## More Topics

* [Configuring ConfigModule](https://github.com/DagonMetric/ng-config/wiki/ConfigModule)
* [Exploring ConfigService API](https://github.com/DagonMetric/ng-config/wiki/ConfigService)
* [Using ConfigPipe](https://github.com/DagonMetric/ng-config/wiki/ConfigPipe)
* [Using StaticConfigLoaderModule](https://github.com/DagonMetric/ng-config/wiki/StaticConfigLoaderModule)
* [Using HttpConfigLoaderModule](https://github.com/DagonMetric/ng-config/wiki/HttpConfigLoaderModule)
