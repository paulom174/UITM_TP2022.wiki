Weasy
===

## Project Description

Weasy is a simple tool that allows its users to check the weather within a 5-day range of the current date, in which every city the user requests. 

It consists on a webapp developed using React, which fetchs information thanks to a weather forecast API and it displays it on the screen according to the user's researched city. 

## Business Need

Weasy was not designed to be a competitive in the market. It is supposed to be simple and free application that grants users access to information according to their needs.

## Architecture

The following diagram shows Weasy planed architecture:

![](https://i.imgur.com/eyj4mjv.png)


## Mockups

Still in development

## User story


```gherkin=
Feature: Search Weather by city
  As a User
  I want to search the weather for the next 5 days in a specific city

  Scenario: User searches weather
    Given I'm a visitor User
    When I go to the Home page
    And I write the city name on the header search bar
    And I click on the search icon
    Then the next page will load the requested city weather

```

```gherkin=
Feature: Search hourly weather from a specific city
  As a User
  I want to search how the weather is going to change 
  every 3 hours in a specific city

  Scenario: User searches hourly weather
    Given I'm a visitor User and I've searched the weather of a city
    When I go to the 5-day weather forecast search page
    And I click on one the days displayed
    Then the next page will load the forecasted weather 
         for every 3 hours of the requested city

```

```gherkin=
Feature: Most searched cities suggestion
  As a User
  I want to be presented with a list of the most search cities

  Scenario: User is presented with the most search cities
    Given I'm a visitor User 
    When I open the homepage
    Then I want to be presented with a slider containing the most search cities

```

```gherkin=
Feature: Responsiveness
  As a User
  I want to be able to check the weather in the same conditions in my computer as well as in my phone

  Scenario: User searches the weather on his phone
    Given I'm a visitor User 
    When I open the homepage in my phone
    Then I want to be presented with the same legible information as with the computer.

```

```gherkin=
Feature: WebApp dark/night mode
  As a User
  I want to be able to choose between the default display and a dark/night mode option

  Scenario: User is presented with an icon to switch between modes
    Given I'm a visitor User 
    When I open the homepage
    Then I want to be be able to choose between light and dark mode

```


## Technologies
![](https://i.imgur.com/W1qb4ef.png)





Project Timeline
---
![](https://i.imgur.com/QhyTnQI.png)



## Coding guidelines

### Coding

For this project we are using ESLint, a pluggable linter for JavaScript, for all its services since all the services are node based

### Branching

We decided to use a convention regarding commiting messages. These will follow this structure:


| Type | Description |
| -------- | -------- |
| feat     | a new feature     |
| fix     | a bug fix     |
| build     | changes that affect the build system or external dependencies (example scopes: npm)     |
| docs     | documentation only changes     |
| style     | changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)     |
| refactor     | a code change that neither fixes a bug nor adds a feature     |
| perf     | a code change that improves performance     |
| chore     | changes to the build process or auxiliary tools and libraries such as documentation generation     |

### Merging

There is going to be a main branch which is the **master**. Before starting implementing a feature, the developer should create a merge request. When the feature is complete, the merge request will be on review and only when 2 developers approve, it will be merge onto the main branch.

## Team



| Name                          | Email                      | Role        | 
| ----------------------------- | -------------------------- | ----------- |
| Luís Miguel Almeida Fernandes | w66428@student.wsiz.edu.pl | Developer   | 
| Paulo Jorge Palhau Moutinho   | w66427@student.wsiz.edu.pl | Team Leader | 
| Yeskedir Nurtayev     | w57147@student.wsiz.edu.pl     | Project manager     |








