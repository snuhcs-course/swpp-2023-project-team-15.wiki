# System Design

## System Architecture

We will develop a 3-tier application comprising the presentation, application, and data tiers. 

In the presentation tier, an Android application will be crafted using Kotlin and Jetpack Compose. 

The backend, representing the application tier, will be hosted on Amazon EC2. The typical User API will mainly utilize Django, and machine learning classification will be powered by the Huggingface library and Pytorch. 

For the data tier, we will use RDS with MySQL. Since users will upload images, AWS S3 will also be integrated.

![image](https://github.com/snuhcs-course/swpp-2023-project-team-15/assets/19504579/ea09b114-4a7d-4990-85d6-bdafed847e33)

## Class Diagrams and and Data Models

### Data Model

![data_model](https://github.com/snuhcs-course/swpp-2023-project-team-15/assets/106653382/1277a643-7442-4470-82c5-29f153babb1d)

The following diagram illustrates an Entity Relationship Diagram (ERD) outlining the Django models for our service. Each box corresponds to an individual model and delineates its associated fields. The arrows signify the relationships between the models, capturing the intricate connections within our system.

This database schema represents a system for managing user-generated content related to restaurant experiences. Users can create posts about restaurants, with each post linked to a specific user and restaurant. Users can also establish relationships by following or being followed by other users. Additionally, users can get user tags identified through preference analysis AI, and posts can include multiple photos. The schema also includes a mechanism for users to like posts, creating a many-to-many relationship between users and posts.


### Frontend Class Diagram
<img width="1001" alt="Frontend_class diagram" src="https://github.com/snuhcs-course/swpp-2023-project-team-15/assets/144414644/32c57efc-6156-4417-8a28-57987bafa530">



### Backend Class Diagram
<img width="473" alt="Backend_class diagram" src="https://github.com/snuhcs-course/swpp-2023-project-team-15/assets/144414644/33a21693-bf69-47ec-8cde-331a27f4f3bc">



## Implementation Details

<img width="1638" alt="api" src="https://github.com/snuhcs-course/swpp-2023-project-team-15/assets/106653382/53060780-bccd-4611-afc1-0c36bc4cf064">


Notion Link: https://empty-seagull-0e2.notion.site/d36e1405f45c4ada983e2fce8bf8eede?v=76461792b3b040929ac0ac378ad5afdb&pvs=4


# Testing Plan

This part will be progressed starting from iteration 3

## Unit Testing & Integration Testing

WIP

## Acceptance Testing

WIP

