# Kasa

![Status](https://img.shields.io/badge/Project-Completed-brightgreen)  
![Responsive](https://img.shields.io/badge/Responsive-Yes-success)

> <br />
> This project was developed as part of the OpenClassrooms P11 certification.
> <br /><br />

<br />

Fictional accommodation rental platform built with **React** and **React Router**.  
Kasa is a showcase website for a French company specializing in apartment rentals between individuals. The application reproduces the provided Figma designs and delivers a fully responsive SPA experience.

## Tech stack

<div style="width:100%;">
<table style="width:100%;">
  <tr>
    <th colspan="3" style="text-align:center;">Frontend</th>
  </tr>
  <tr>
    <td align="center">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" width="60" /><br/>React 18+
    </td>
    <td align="center">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="60" /><br/>JavaScript ES6+
    </td>
    <td align="center">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" width="60" /><br/>HTML5
    </td>
  </tr>

  <tr>
    <th colspan="3" style="text-align:center;"><br>Routing & Styling</th>
  </tr>
  <tr>
    <td align="center">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/reactrouter/reactrouter-original.svg" width="60" /><br/>React Router 6
    </td>
    <td align="center">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/sass/sass-original.svg" width="60" /><br/>SCSS / BEM
    </td>
    <td align="center">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg" width="60" /><br/>CSS3
    </td>
  </tr>

  <tr>
    <th colspan="3" style="text-align:center;"><br>Tooling</th>
  </tr>
  <tr>
    <td align="center">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vite/vite-original.svg" width="60" /><br/>Vite
    </td>
    <td align="center">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" width="60" /><br/>Node.js
    </td>
    <td align="center">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/eslint/eslint-original.svg" width="60" /><br/>ESLint / Prettier
    </td>
  </tr>
</table>
</div>

## Installation

Clone the project :

```bash
git clone https://github.com/aalexandree-g/P11Kasa.git
cd P11Kasa
```

Install dependencies :

```bash
npm install
```

Start the development server :

```bash
npm run dev
```

## Features Overview

### Home Page

- Displays all available accommodations from data source

- Dynamic cards linking to individual housing pages

- Clean layout matching Figma mockups

- Fully responsive grid system

### Accommodation Page

- Route based on dynamic parameter `/accommodation/:id`

- Interactive slideshow gallery

- Collapsible sections for description and equipment

- Host badge and rating stars

- Tag display component

- Automatic scroll-to-top on navigation

### Error Handling

- Custom 404 page for unknown routes

- Redirection when accommodation ID is invalid

## 📸 Screenshots

### Home

![Home Page](./screenshots/home.png)

### Accommodation

![Accommodation Page](./screenshots/accommodation.png)

### About

![About Page](./screenshots/about.png)

### 404

![404 Page](./screenshots/404.png)
