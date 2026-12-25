# Portfolio-Website
Everything is simple. A specialist's portfolio is a list of work or projects completed by him. A portfolio is needed in order to show his professional level.
## Portfolio: https://portfolio-magamed.netlify.app/

![Image alt](https://github.com/AndyMagwayer/Portfolio-Website/blob/main/Screenshot%202023-09-17%20094045.png)
# My Portfolio Website

This is a personal portfolio website that showcases my work, skills, and experiences as a software developer. The website is designed to provide a visually appealing and user-friendly interface for visitors to navigate through my projects and learn more about me.

## Features

- **Home Page**: The home page provides a brief introduction about myself and highlights my key skills and expertise. It also includes a call-to-action section to encourage visitors to explore further.

- **Projects**: This section showcases a selection of my best projects. Each project is displayed with a thumbnail image, a short description, and a link to view more details. Visitors can easily browse through the projects and get a glimpse of my technical abilities.

- **Skills**: This page provides a detailed list of my technical skills and proficiencies. It includes programming languages, frameworks, tools, and methodologies that I am proficient in. This section helps potential employers or clients understand my technical expertise.

- **Experience**: This section outlines my professional experience, including previous job positions, internships, or freelance work. It includes details such as company names, job titles, and a brief description of my responsibilities and achievements in each role.

- **Contact**: The contact page provides visitors with a convenient way to get in touch with me. It includes a contact form where users can submit their inquiries or messages directly to my email address. Additionally, my social media profiles and professional networks are also provided for alternative contact methods.

## Technologies Used

- HTML5: Used for structuring the web pages and content.
- CSS3: Used for styling and layout of the website.
- JavaScript: Used for interactive features and dynamic content.
- Bootstrap: Utilized the Bootstrap framework for responsive design and pre-built components.
- GitHub Pages: Hosted the website on GitHub Pages for easy deployment and accessibility.

## Deployment

The website is deployed using GitHub Pages, which allows for easy hosting and sharing of static web pages directly from a GitHub repository. The repository contains all the necessary files and assets for the website, including HTML, CSS, JavaScript, and media files. Any updates or changes made to the repository will be automatically reflected on the live website.

## Conclusion

This portfolio website serves as a showcase of my skills, projects, and experiences in the field of software development. It is designed to provide an engaging and informative experience for visitors, allowing them to learn more about me and my work. The website is easily accessible through GitHub Pages and can be further customized and expanded as my portfolio grows.


# Contact with me for asking questions or colaboration:
https://www.instagram.com/andymagwayer/
<br>
https://dashboard.clerk.com/

## Stop the typing timer after the final character

In [script.js](script.js), the `writeText` helper schedules an 80ms interval and increments `current` while characters remain, but it never clears the interval after the text finishes. The text stops changing while the callback continues to run. When adapting the helper, retain the interval handle and clear it when the final character is written; if the animation can restart, clear any previous handle first. Inspect timer behavior separately from full-page scrolling.
