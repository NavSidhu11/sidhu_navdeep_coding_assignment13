# UI Component Garden  
## WEBD-3012: Assignment 12  
Navdeep Sidhu

---

## Project Overview

UI Component Garden is a reusable component library built using React, TypeScript, Vite, Styled-Components, and Storybook.

This project demonstrates how to design, test, document, and deploy production-ready UI components using modern frontend tools. Each component is fully responsive, supports default and disabled states, includes interactive Storybook controls, and is validated with automated tests.

The production build is containerized using Docker and served through Nginx on port 8083.

---

## Technologies Used

- React 18  
- TypeScript 5  
- Vite 5  
- Styled-Components  
- Storybook 8  
- Jest  
- Testing Library  
- jest-styled-components  
- Docker  
- Nginx  

---

## Components Included

The following components are implemented:

- Button  
- Label  
- Text  
- Table  
- TableHeader  
- TableRow  
- TableCell  
- TableFooter  
- Dropdown  
- RadioButton  
- Img  
- HeroImage  
- Card  

Each component folder contains:

- Component.tsx  
- Component.types.ts  
- Component.stories.tsx  
- Component.tests.tsx  
- index.ts  

All components:
- Use Styled-Components for styling  
- Include a default and disabled state  
- Visually change when disabled (greyed out + not-allowed cursor)  
- Include at least two passing tests  
- Are responsive across screen sizes  

---

## Running the Project Locally

### Install dependencies

```bash
npm install --legacy-peer-deps
```

### Start development server

```bash
npm run dev
```

Open in browser:
http://localhost:5173

---

## Running Storybook

```bash
npm run storybook
```

Open in browser:
http://localhost:6006

Storybook allows you to modify component properties such as text, background color, and disabled state using interactive controls.

---

## Running Tests

All components include automated tests to verify:

1. The component renders correctly  
2. The disabled state changes styling  

Run tests using:

```bash
npm test
```

All test suites pass successfully.

---

## Production Build

To generate an optimized production build:

```bash
npm run build
```

Vite outputs optimized static files into the `dist` folder.

---

# Docker Deployment (Port 8083)

This project uses a multi-stage Docker build:

Stage 1:
- Builds the production version using Node

Stage 2:
- Serves optimized static files using Nginx

---

## Build Docker Image

```bash
docker build -t sidhu_navdeep_coding_assignment12 .
```

---

## Run Docker Container

```bash
docker run -d --name sidhu_navdeep_coding_assignment12 -p 8083:8083 sidhu_navdeep_coding_assignment12
```

---

## Access the Application

Open in browser:
http://localhost:8083

---

## Stop and Remove Container

```bash
docker stop sidhu_navdeep_coding_assignment12
docker rm sidhu_navdeep_coding_assignment12
```

---

## Assignment Requirements Met

✔ Component library created using React and Storybook  
✔ All required components implemented  
✔ Each component follows required folder structure  
✔ Styled-Components used for styling  
✔ Fully responsive design  
✔ Default and disabled states implemented  
✔ Storybook controls included  
✔ At least two tests per component  
✔ Production build generated using Vite  
✔ Docker multi-stage build implemented  
✔ Hosted on localhost:8083  
✔ Container name follows assignment specification  
✔ Working directory named sidhu_navdeep_ui_garden  

---

## Author

Navdeep Sidhu  
Full Stack Web Development  
Red River College Polytechnic  