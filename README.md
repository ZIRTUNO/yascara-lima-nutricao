# Yáscara Lima · Nutrição

Site da nutricionista Yáscara Lima. A página apresenta a consultoria, o acompanhamento com plano alimentar e as parcerias profissionais. Quem visita pode conhecer cada serviço e iniciar uma conversa pelo WhatsApp.

![Página inicial de Yáscara Lima, com a chamada “Nutrição que transforma sua rotina por inteiro” e uma fotografia da nutricionista.](docs/inicio.webp)

## Executar localmente

Com Python 3 instalado, rode os comandos abaixo e abra [localhost:8000](http://localhost:8000).

```bash
git clone https://github.com/ZIRTUNO/yascara-lima-nutricao.git
cd yascara-lima-nutricao
python -m http.server 8000 --bind 127.0.0.1
```

O navegador carrega o HTML, o CSS e o JavaScript diretamente. Para publicar, sirva a raiz do repositório em uma hospedagem estática.

## Onde editar

| Alteração | Arquivo |
| --- | --- |
| Textos, serviços e links de contato | [index.html](index.html) |
| Cores e tipografia | [css/base.css](css/base.css) |
| Estilos de cada seção e ajustes para celular | [css/main.css](css/main.css) e [css/responsive.css](css/responsive.css) |
| Menu móvel e navegação entre seções | [js/mobile-menu.js](js/mobile-menu.js) |
| Fotografias, marca e ícones | [assets/](assets/) |

Ao alterar a navegação, confira no celular se o menu abre, se cada link leva à seção esperada e se a tecla `Esc` fecha o painel.

## Equipe e responsáveis

| Papel | Responsável |
| --- | --- |
| Desenvolvimento | Pedro Paiva Mautone Campos · [@Pedrowtst](https://github.com/Pedrowtst) |
| Publicação do repositório | [Zirtuno](https://github.com/ZIRTUNO) |
| Cliente / nutricionista | Yáscara Lima · [@yascaralima](https://www.instagram.com/yascaralima/) |

## Uso da marca e das imagens

O projeto não declara licença de código aberto. A reutilização da marca, das fotografias e da identidade visual depende de autorização.
