# Projeto: Menu Apple Fisheye — jQuery

Recriação do efeito Fisheye da dock do macOS usando jQuery. Os ícones crescem ao receber o hover e voltam ao tamanho original com animação suave.

## Tecnologias

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=flat&logo=jquery&logoColor=white)

## Como funciona

Cada ícone usa o evento `hover` do jQuery com `.animate()` para crescer de 70×70px para 100×100px ao receber o mouse, com ajuste de `margin-top` para manter o alinhamento. Ao sair, reverte com a mesma animação.

## Estrutura

```
Projeto_Menu_Apple_Fisheye_jQuery/
├── index.html
├── style.css
├── script.js
└── jquery-3.1.0.min.js
```

## Como visualizar

```bash
git clone https://github.com/WilliamBassedone/projeto-menu-apple-fisheye-jquery.git
cd projeto-menu-apple-fisheye-jquery
```

Abra o `index.html` no navegador. Nenhuma dependência externa necessária.
