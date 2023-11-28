## Jest

### package install
```bash
yarn add -D jest @types/jest ts-node ts-node ts-jest @testing-library/react identity-obj-proxy jest-environment-jsdom @testing-library/jest-dom jest-svg-transformer
```

### edit `package.json`
```json
"scripts":{
    "test": "jest"
 }
```

### add jest config file
- create `jest.config.ts` at root
```javascript
export default {
  testEnvironment: "jsdom",
  transform: {
    "^.+\\.tsx?$": "ts-jest",
  },
  moduleNameMapper: {
    "^.+\\.svg$": "jest-svg-transformer",
    "\\.(css|less|sass|scss)$": "identity-obj-proxy",
  },
  setupFilesAfterEnv: ["<rootDir>/jest.setup.ts"],
};
```

### add jest setup file
- create `jest.setup.ts` at root
```javascript
import '@testing-library/jest-dom';
```

- if it doesn't work, try
```javascript
import "@testing-library/jest-dom/extend-expect";
```

- if lint error occurs, try this.
```javascript
// .eslintrc.cjs
module.exports = {
  env: {
    ...,
  	module: "node",
  }
}
```

### edit tsconfig
```json
{
	"compilerOptions": {
            "esModuleInterop": true      
    }
}
```