# Industry Tip Jars Architecture

## Project structure
This project is built using a monorepo to make it easier to collaborate and work together using the GitHub projects and actions tooling. We currently have a `server` folder that houses the Ruby on Rails backend API and a `web` directory which houses our Next.js frontend application. Both of these have workflow tooling in the outer `.github/workflows` directory. Any CI tooling should be added and adjusted there.

## Frontend architecture
We're building the frontend using the popular React server side rendering framework called [Next.js](https://nextjs.org/). This framework allows us to build pages using the familiar React library while also having the advantages of SEO and SSR. Both of which will be huge for the project we're building. 

We have started out using the Material style guide for the front end to make it easy to spin up without full fledged designs. We will probably come back and swap some of these components out with our own custom theme once we have the MVP working.

## Server
The backend API server is built using Ruby on Rails. We built it using this to maximize our developer time. We didn't want to waste time learning a brand new language or tool when we are most familiar with Ruby on Rails. This application is where we're going to be storing our user data, user profile information and business information. No payment information or details will be stored in this application. Payments will be done on the front end by linking to various third parties that the user enters in their profile.

We are using Rubocop for linting our ruby code as well as RSpec for writing our specs.

Here is an initial snapshot of what the data model might look like for the MVP:

![image](https://user-images.githubusercontent.com/20227290/79002675-f487d780-7b1e-11ea-8b50-d63f8ac8fbca.png)