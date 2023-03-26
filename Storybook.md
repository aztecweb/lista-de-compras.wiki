# Sobre o Storybook

O [Storybook](https://storybook.js.org/) é um ferramenta frontend para testar componentes e suas variações de forma isolada do resto do projeto.

# Criar um stories

Stories é que o Storybook chama cada página de documentação. São as "histórias" ou a documentação de um componente e seus estados.

## Exemplo de um Stories

**Button.stories.ts** (Stories + Typescript)

```ts
// Importa os tipos Typescript/React do Storybook.
import type { Meta, StoryObj } from '@storybook/react';

// Importa o componente "Button".
import { Button } from './Button';

// "meta" são os "metadados" do Stories.
const meta: Meta<typeof Button> = {
  title: 'Example/Button',
  component: Button,
  tags: ['autodocs'],
  argTypes: {
    backgroundColor: { control: 'color' },
  },
};

export default meta;
type Story = StoryObj<typeof Button>;


export const Primary: Story = {
  args: {
    primary: true,
    label: 'Button',
    size: 'medium'
  },
};

export const Secondary: Story = {
  args: {
    ...Primary.args,
    primary: false,
  },
};

export const Large: Story = {
  args: {
    ...Primary.args,
    size: 'large',
  },
};

export const Medium: Story = {
  args: {
    ...Primary.args,
    size: 'medium',
  },
};

export const Small: Story = {
  args: {
    ...Primary.args,
    size: 'small',
  },
};
```
**Esse é o componente que está sendo importado no Stories acima:**

**Button.tsx** (Componente React + Typescript)

```tsx
import React from 'react';
import './button.css';

interface ButtonProps {
  /**
   * Is this the principal call to action on the page?
   */
  primary?: boolean;
  /**
   * What background color to use
   */
  backgroundColor?: string;
  /**
   * How large should the button be?
   */
  size?: 'small' | 'medium' | 'large';
  /**
   * Button contents
   */
  label: string;
  /**
   * Optional click handler
   */
  onClick?: () => void;
}

/**
 * Primary UI component for user interaction
 */
export const Button = ({
  primary = false,
  size = 'medium',
  backgroundColor,
  label,
  ...props
}: ButtonProps) => {
  const mode = primary ? 'storybook-button--primary' : 'storybook-button--secondary';
  return (
    <button
      type="button"
      className={['storybook-button', `storybook-button--${size}`, mode].join(' ')}
      style={{ backgroundColor }}
      {...props}
    >
      {label}
    </button>
  );
};
```

## Metadados do Stories

Os dados sobre o Stories serão criados dentro de um Objeto e serão exportados como ***default***. Esses dados serão lidos pelo Storybook para saber, por exemplo, o título, qual componente será renderizado, tags de plugins, etc. 

```tsx
// ...

const meta: Meta<typeof Button> = {
  title: 'Example/Button',
  component: Button,
  tags: ['autodocs'],
  argTypes: {
    backgroundColor: { control: 'color' },
  },
};

// ...
```

- **Title**: É o título do componente. Separando por "/" é possível colocar o nível onde o componente está localizado no UI do Storybook. Neste exemplo acima, o componente está dentro de de "Example".
- **Component**: É o componente que será importado, neste caso, o Button.
- **Tags**: responsável por gerar automaticamente uma renderização, neste caso, cria um seção de documentação com todos os estados do componente, com o "autodocs".
- **argTypes**: Atributos que podem ser modificados, normalmente são variáveis que alteram algum estado do componente. Neste exemplo, a variável "backgroundColor" altera o valor que está dentro do componente que é renderizado no Storybook. Foi utilizado o "control" com valor "color" que cria um controle para selecionar uma cor hexadecimal.

![Storybook](images/Button_001.gif)

## Criando um componente

Para ter um Stories é necessário primeiro ter um componente criado. Para criar um componente utilizando React, siga os passos a seguir.

Crie um novo arquivo para seu componente. É recomendado criar uma pasta com o nome descritivo do componente dentro da pasta **"components"**, dentro de **src**. O Arquivo deve ter o `NomeDoComponente` seguido por `.tsx`. Ex: `Button.tsx`. 
Criado o arquivo, siga para a construção do componente. Comece declarando a interface que vai nomear os tipos das propriedades do Componente.

```tsx
// Declara a interface contendo os tipos do componente Button.
interface ButtonProps {
// Atribua um tipo boolean para descrever se o componente é primario ou não.
// A interrogação '?' é utilizada para dizer que o tipo é opcional.
  primary?: boolean;

// Atribua o tipo string para o controlador de cores do seu componente, caso 
//venha utilizar esse controlador nos stories.
  backgroundColor?: string;

// Label será o texo do seu componente e portanto deve ser do tipo do string.
  label?: string;

// O evento onClick do botão é uma função do tipo void e é opcional.
  onClick?: () => void;
}

```
Agora que foi declarado uma interface com os tipos do componente, prossiga para a criação da função do componente.

Logo abaixo da interface escreva a função para o componente.
```tsx
...

// Declara função do componente Button e os seus atributos seguindo a regra de tipos da interface.
export const Button = ({
    primary = false,
    backgroundColor,
    label,
    ...props
    
  }: ButtonProps) => {
    return (
      <button className='botao botao-exemplo'>Exemplo</button>  
    )
  }

/* 
“Props” é uma forma reduzida de dizer propriedades. Elas são usadas para passar 
dados entre componentes. O fluxo de dados do React entre componentes é 
unidirecional (somente do componente pai para o componente filho)
*/
```

Agora você já tem um componente pronto mas por enquanto não possui nenhuma estilização e também nenhum dos atributos que você declarou estão sendo realmente utilizados no elemento do seu componente.

Crie um arquivo para os estilos do seu componente. O arquivo de estilos deve ter a sua nomenclatura utilizando o `NomeDoComponente` seguido por `.css`. Ex: `Button.css`.

Depois de criado o arquivo de estilos, importe ele no arquivo do seu componente. Na primeira linha do arquivo `Button.tsx` faça a importação.
```tsx
// Importa arquivos de estilos
import './Button.css';
...
```

Agora vamos a construção do arquivo de estilos:

```css
/* Referenciando a className do elemento button do seu componente*/
.button-example {
    display: inline-block;
    background-color: #F9A109;
    border: 0;
    border-radius: 12px;
    color: #fff;
    cursor: pointer;
    font-family: 'Quicksand', sans-serif;
    font-size: 16px;
    font-weight: 700;    
    padding: 20px 25px;
}
```
Após finalizar o arquivo de estilos do seu componente, retorne ao arquivo do Componente para declarar os atributos necessário nos elementos. Nesse exemplo, edite o elemento `<button>` com os atributos desejados.

```tsx
...
export const Button = ({
    primary = false,
    backgroundColor,
    label = 'exemplo',
    ...props
    
  }: ButtonProps) => {
    return (
      <button 
      type = 'button'
      className='botao botao-exemplo'
      style={{ backgroundColor }} 
      // É necessário utilizar o background color como atributo de estilo. 
      // Lembre-se que ele será utilizado para referênciar o controlador
      // de cores no stories. 
      {...props}
      >
      {label} 
      </button>  
    )
  }
``` 
Com todos esses passos concluídos, você terá um componente funcional.

## Criando um Stories

Tendo um componente pronto, é hora de criar um arquivo novo de Stories e importar o seu componente.

Crie um arquivo de Stories do seu componente. O nome do seu arquivo deve ser o `NomeDoComponente` seguido por `.stories.ts`. por exemplo: `Button.stories.ts`.

Agora vamos importar o seu componente dentro do arquivo `Button.stories.ts`.

```ts
// Começamos importando o Meta e o StoryObj.
import type { Meta, StoryObj } from '@storybook/react';

// Então importamos o componente.
import { Button } from './Button';

// Agora vamos declarar os metadados dos Stories e o Stories.
const meta = {
    title: 'Itens/Button',
    component: Button,
    tags: ['autodocs'],
    argTypes: {
        backgroundColor: {control: 'color'}
    },
} satisfies Meta<typeof Button>;

export default meta;

type Story = StoryObj<typeof meta>

export const Primario: Story = {}
```
Com isso você já tem um Stories criado. Para informações sobre os "metadados" 
declarado no código, volte a seção de [Metadados do Story](#metadados-do-stories).

### Criando um estado do componente

```ts
// Exporta como "Primario" e declara os tipos como um "Story".
export const Primario: Story = {
    args: {
        primary: true,
        label: 'Save',
    },
};
```

O objeto **"args"** contém valores de variáveis que o componente irá receber no Storybook e mudam de acordo com o estado. Estas variáveis podem estar definidas dentro do componente.

### Exemplo de componente na interface

Confira uma imagem de exemplo de um componente de botão, na interface do Storybook.

![Exemplo de componente na interface](./images/Button_example.png)