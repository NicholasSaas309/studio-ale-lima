# Studio Ale Lima — Landing Page

Landing page de captação para o **Studio Ale Lima**, especialista em **Mega Hair**,
progressiva e escova. O objetivo da página é gerar contato no **WhatsApp** para
avaliação e orçamento (serviços sob avaliação). Pensada para rodar em tráfego pago.

## Conteúdo
- Hero com chamada principal e CTA de WhatsApp
- Serviços (Mega Hair, Progressiva, Escova, Avaliação)
- Técnicas de Mega Hair (Nó Italiano, Ponto Americano, Cola de Queratina, Fita Adesiva, TicTac)
- Galeria de trabalhos (vídeos verticais 9:16)
- Como funciona a avaliação (3 passos)
- FAQ e rodapé com Instagram e WhatsApp

## Stack
Site estático: um único `index.html` (HTML + CSS + JS inline), sem build.
- `assets/img/` — logo e posters dos vídeos
- `videos/` — vídeos dos trabalhos (`trabalho-01.mp4` … `trabalho-10.mp4`)

## Deploy
`index.html` está na raiz, então `/` resolve direto — sem erro 404.

**Vercel:** importe o repositório (preset **Other**, sem build, Output Directory `./`).
O `vercel.json` já configura URLs limpas. Cada push para `main` publica automaticamente.

## Contato
- Instagram: [@studioalelima_](https://www.instagram.com/studioalelima_)
- WhatsApp: (21) 99076-6586
