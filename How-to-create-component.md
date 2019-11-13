In Things Factory, user can create components and use them by himself. HatioLab provides presets for efficient component development.
## Development Environment Configuration

Fist of all, use [npm](https://www.npmjs.com/) to install [Yeoman](http://yeoman.io/), [Yarn](https://yarnpkg.com/) and generator-things. ([NodeJS](https://nodejs.org/) should be installed before this step)

```bash
npm install -g yo yarn generator-things
```

After installation, you can make a new project.

## Creating a project

Create a directory to work with.

```bash
mkdir things-scene-switch
```

Go to the directory and create a new component project.

```bash
cd things-scene-switch #Go to the directory
yo things:incubator #create a new component project
```

`yo things:incubator` This command creates a basic framework for your project. You can also configure multiple components in one project.
The structure of a component can be roughly divided into ** component source **, ** template **, and ** editor **. 

### Create component source

The source of the component determines what action the component will perform and how it will be drawn on the screen.
Create a preset for the component source with the command below.

```bash
yo things:scene-component #canvas-based components
yo things:scene-html-component #HTML-based components
```

> **NOTE** Be careful not to use JavaScript keywords in component names.

Creating a component generates a script file with the component name in the `src` directory and imports it into the` index.js` file.
### Create Template

The template adds the components you create to the modeler and determines the initial values ​​of the components.
Create a template with the following command.

```bash
yo things:shell-template
```

```js
import icon from './my-component.png';

export default {
  type: 'my-component',
  description: 'my-component',
  group: 'etc',
  /* line|shape|textAndMedia|chartAndGauge|table|container|dataSource|IoT|3D|warehouse|form|etc */
  icon,
  model: {
    type: 'my-component',
    left: 10,
    top: 10,
    width: 200,
    height: 200,
    fillStyle: 'cyan',
    strokeStyle: 'darkgray'
  }
};
```

The script and PNG images are created under the `templates` directory and imported into the` index.js` file. You can modify the image file that is displayed in the component bar.

### Create editor

The editor implements the layout of the component properties window.

```bash
yo things:shell-editor
```

The script is created under the `src / editors` directory and imported into the` index.js` file.
Adding an editor allows you to use the editor layout by modifying the `NATURE` of the component source.

`src/editors/index.js`:

```js
export default [{
  type: "my-component",
  element: MyComponentEditor.is
}];
```

`src/my-component.js`:

```js
const NATURE = {
  mutable: false,
  resizable: true,
  rotatable: true,
  properties : [{
    type: 'my-component', // Using editor name
    label: '',
    name: 'config'
  }]
}
```

## Test

In the middle of development, You can test your component by running the server.
```bash
yarn install #Install Required Packages
yarn migration #Generate sample data
yarn serve:dev #Execute test -p [port] Specify port as option, default is 3000
```

After the whole steps, you can test it by connecting to [http: // localhost: 3000] (http: // localhost: 3000) in your browser.
