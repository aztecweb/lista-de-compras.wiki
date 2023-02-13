# Sobre o Storybook

O [Storybook](https://storybook.js.org/) é um ferramenta frontend para testar componentes e suas variações de forma isolada do resto do projeto.

# Criar um stories

Stories é que o Storybook chama cada página de documentação. São as "histórias" ou a documentação de um componente e seus estados.

## Exemplo de um Stories

**Button.stories.tsx** (Stories + Typescript)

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

