# ArtFox

Site institucional da **ArtFox Comunicação Visual**, empresa de Urussanga - SC especializada em comunicação visual e impressão offset/digital (fachadas, letreiros, adesivos, banners, cartões de visita, material corporativo, entre outros).

O site apresenta a empresa, os serviços oferecidos, um portfólio de trabalhos e um canal direto de contato (telefone, e-mail, WhatsApp e localização no mapa), com o objetivo de atrair clientes e gerar solicitações de orçamento.

## Páginas

- **Início** — apresentação da marca e chamada para orçamento.
- **Sobre** — história da empresa e missão/visão/valores.
- **Serviços** — lista dos serviços prestados.
- **Portfólio** — galeria de trabalhos realizados.
- **Contato** — telefone, WhatsApp, e-mail, horário de atendimento e mapa com a localização.

## Tecnologias

- [React](https://react.dev/) 19
- [Vite](https://vite.dev/) — build e dev server
- [React Router](https://reactrouter.com/) — navegação entre páginas
- [Tailwind CSS](https://tailwindcss.com/) — estilização
- [Lucide React](https://lucide.dev/) — ícones

## Como executar

### Pré-requisitos

- [Node.js](https://nodejs.org/) instalado (versão 18 ou superior)

### Passo a passo

1. Instale as dependências:

   ```bash
   npm install
   ```

2. Inicie o servidor de desenvolvimento:

   ```bash
   npm run dev
   ```

3. Abra o endereço exibido no terminal (por padrão [http://localhost:5173](http://localhost:5173)) no navegador.

### Outros comandos disponíveis

| Comando           | O que faz                                         |
| ------------------ | -------------------------------------------------- |
| `npm run dev`      | Sobe o servidor local com hot-reload               |
| `npm run build`    | Gera a versão de produção na pasta `dist/`         |
| `npm run preview`  | Serve localmente o build de produção para conferir |
| `npm run lint`     | Roda o ESLint no projeto                           |

## Estrutura do projeto

```
src/
├── components/     # Header, Footer e componentes compartilhados
├── pages/          # Uma página por rota (Home, Sobre, Serviços, Portfólio, Contato)
├── App.jsx         # Definição das rotas
└── main.jsx        # Ponto de entrada da aplicação
public/             # Imagens e arquivos estáticos (logo, fotos de serviços etc.)
```
