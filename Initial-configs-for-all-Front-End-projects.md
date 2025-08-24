# Padronização Front

---

# Configuração de Prettier, ESLint, Husky, Lint-Staged e Commitlint

## 1. Instalar o Prettier

```bash
yarn add --dev --exact prettier
```

### Criar o arquivo `.prettierrc`

```json
{
  "bracketSpacing": true,
  "endOfLine": "lf",
  "printWidth": 80,
  "trailingComma": "all",
  "singleQuote": true,
  "tabWidth": 4,
  "semi": true,
  "plugins": ["prettier-plugin-tailwindcss"]
}

```

---

## 2. Instalar `eslint-config-prettier`

```bash
yarn add -D eslint-config-prettier

```

---

## 3. Instalar Husky e Lint-Staged

```bash
yarn add --dev husky lint-staged
npx husky init

```

### Criar `.lintstagedrc`

```json
{
    "*.{js,jsx,ts,tsx}": ["prettier --write", "eslint --fix"],
    "*.{json,scss,css,md}": ["prettier --write"]
}

```

### Ajustar `.husky/pre-commit`

```bash
yarn lint-staged
yarn test

```

### Conferir `.huskyrc`

```json
{
  "hooks": {
    "pre-commit": "yarn lint-staged"
  }
}

```

---

## 4. Configurar extensões do VS Code

Criar pasta `.vscode` e os arquivos:

**`extensions.json`**

```json
{
  "recommendations": [
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    "bradlc.vscode-tailwindcss"
  ]
}

```

**`settings.json`**

```json
{
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
        "source.fixAll.eslint": "explicit",
        "source.sortImports": "explicit"
    },
    "editor.defaultFormatter": "esbenp.prettier-vscode"
}
```

---

## 5. Instalar e configurar ESLint

```bash
yarn add --dev eslint @eslint/js typescript typescript-eslint eslint-plugin-import eslint-plugin-react-hooks eslint-plugin-react-refresh eslint-plugin-react

```

### Criar `eslint.config.js`

```jsx
import js from '@eslint/js';
import reactHooks from 'eslint-plugin-react-hooks';
import reactRefresh from 'eslint-plugin-react-refresh';
import globals from 'globals';
import tseslint from 'typescript-eslint';

export default tseslint.config(
    // Ignorar pastas/arquivos globais
    {
        ignores: [
            'node_modules',
            'dist',
            'build',
            'coverage',
            '*.config.js',
            '.eslintrc.js',
            'jest.config.ts',
        ],
    },

    // Regras base JS
    js.configs.recommended,

    // Regras base TS (v8+)
    ...tseslint.configs.recommended,

    // Suas regras do projeto
    {
        files: ['**/*.{ts,tsx,js,jsx}'],
        languageOptions: {
            ecmaVersion: 2023,
            sourceType: 'module',
            globals: {
                ...globals.browser,
                ...globals.node,
            },
        },
        plugins: {
            'react-hooks': reactHooks,
            'react-refresh': reactRefresh,
        },
        rules: {
            '@typescript-eslint/no-empty-object-type': 'off',
            // TS
            '@typescript-eslint/no-unused-vars': [
                'warn',
                {
                    argsIgnorePattern: '^_',
                    varsIgnorePattern: '^_',
                    ignoreRestSiblings: true,
                },
            ],
            '@typescript-eslint/consistent-type-imports': [
                'error',
                { prefer: 'type-imports' },
            ],

            // React Hooks
            'react-hooks/rules-of-hooks': 'error',
            'react-hooks/exhaustive-deps': 'warn',

            // React Fast Refresh (Vite)
            'react-refresh/only-export-components': [
                'warn',
                { allowConstantExport: true },
            ],

            // Gerais
            'no-console': ['warn', { allow: ['warn', 'error'] }],
            'no-debugger': 'error',
        },
    },
);

```

---

## 6. Criar ou ajustar `tsconfig.json`

```json
{
    "compilerOptions": {
        "target": "ESNext",
        "lib": ["dom", "dom.iterable", "esnext"],
        "allowJs": true,
        "skipLibCheck": true,
        "esModuleInterop": true,
        "allowSyntheticDefaultImports": true,
        "strict": true,
        "strictNullChecks": true,
        "forceConsistentCasingInFileNames": true,
        "module": "esnext",
        "moduleResolution": "node",
        "resolveJsonModule": true,
        "isolatedModules": true,
        "noEmit": true,
        "jsx": "react-jsx",
        "noFallthroughCasesInSwitch": true,
        "typeRoots": ["./node_modules/@types", "./src/types"],
        "baseUrl": "./src",
        "paths": {
            "@components/*": ["components/*"],
            "@assets/*": ["assets/*"],
            "@utils/*": ["utils/*"]
        }
    },
    "include": [
        "src/**/*.ts",
        "src/**/*.tsx",
        "src/types/**/*.d.ts",
        "src/__mocks__/*"
    ],
    "exclude": ["node_modules", "build", "dist"]
}

```

---

## 7. Instalar e configurar git-commit-msg-linter

```bash
yarn add git-commit-msg-linter -D

```

Adicionar na pasta .husky o arquivo  {commit-msg}:

```jsx
.git/hooks/commit-msg $1
```

---