# Product backlog

## Minimum viable product

### Product Backlog 1

**As a user**, I want to **register using my existing Google, or GitHub account** so that I can **access the system without needing to specify a new username and password**.

Test case 1

  
### 

### Product Backlog 2

**As a user**, I want **accounts from different login providers to be linked together** so that I **don’t end up with multiple separate accounts**.

Test case 2

### 

### Product Backlog 3

**As a logged-in user**, I want to **create new collections of flashcards with custom names** so that I can **easily distinguish and choose which collection to review**.

Test case 3
Test case 4

### Product Backlog 4

**As the creator of a collection**, I want to be able to **update the name, description, and flashcards** in my collection so that I can **keep it accurate and up to date**.

Test case 5

### 

### Product Backlog 5

**As the creator of a collection**, I want to **delete it** so that my **"My Collection" bar not get cluttered**.

Test case 5

### 

### Product Backlog 6

**As a logged-in user**, I want to **review flashcards in a dedicated interface that shows questions first and reveals answers on demand** so that I can **test my knowledge effectively**.

Test case 6
Test case 7

## Future development

### Product Backlog 7

**As a user**, I want to **use a guest account** so that I can **access the system without needing to link it my private account**.

### Product Backlog 8

**As a user**, I want to **access and use the application on any device with a consistent experience** so that I can **study and test my knowledge regardless of the device used**.

### Product Backlog 9

**As a logged-in user**, I want to **browse through public collections and add them to my "My Collection" bar** so that I can **use other people's collections**.

### Product Backlog 10

**As a logged-in user**, I want to **remove public collections from my "My Collection" bar** so that the **bar does not get cluttered**.

### Product Backlog 11

**As the creator of a collection**, I want to **submit my collection as public** so that **others can access and benefit from it**.

### Product Backlog 12

**As a logged-in user**, I want to **upload a document file and have the system convert it into flashcards** so that I can **start learning faster instead of spending time creating flashcards manually**.


***

<br/>


# Tests
## Test-Cases

## 1. TC. Registering and authenticating

**Actors**

- User
- The application

**Description**

This use case describes how a user registers for an account using their existing Google account.

**Preconditions**

- User has an existing Google account
- User is not logged into the application

**Main Flow**

1. User selects Google login option
2. The application asks user for permission to use Google for registering
3. User authorizes registration with their google account
4. The application displays the main interface of the application to user. The main interface contains a welcome message.

**Postcondition**

- User is logged into the application and is shown the main interface of the application where one can interact with buttons and the user's name and email is shown in the bottom left.

## 2. TC. Linking different authentication providers

**Actors**

- User
- The application

**Description**

This use case describes how a user registers or logs in through a different authentication provider using the same email address to link accounts

**Preconditions**

- User has an existing Memora account, created trough provider A
- The user has a collection in their “My Collection” bar associated with their account
- User is not currently logged into the application

**Main Flow**

1. User selects login option different than provider A but that uses the same email as the provider A
2. The application asks the user for permission to link the new provider login with the existing account
3. User authorizes registration/login
4. The application displays the main interface of the application to user with the users's specific collection in the "My collection" bar.

**Postcondition**

- User is logged into the application
- The main interface is displayed with interactive buttons, and the user’s name and email are shown in the bottom left
- The user have access to their collection regardless of login provider used

## 3. TC. Create Collection and add flashcard

**Actors**

- Logged-in User
- The Memora application

**Description**

This use case describes how a logged-in user creates a new collection of flashcards with a custom name.

**Preconditions**

- User is logged into the application

**Main Flow**

1. User selects "+ Add Collection" button
2. The user enters custom name and description for the collection and submits the form.
3. The user enters question and answer and submits the form trough "Add card"
4. The flashcard with question and answer appears in the "Added cards" container

**Postcondition**

- A new collection with the user-specified name is created and shown in the "My collection" bar.

## 4. TC. Create Collection without name

**Actors**

- Logged-in User
- The Memora application

**Description**

This use case describes how the application will perform when entering wrong credentials

**Preconditions**

- User is logged into the application

**Main Flow**

1. User selects "+ Add Collection" button
2. The user does not enter a custom name for the collection and submits the form.
3. The application detects invalid input, an error message is shown

## 5. TC. Add flashcards to the collection created by the user

**Actors**

- Logged-in User
- The Memora application

**Description**

This use case describes how a logged-in user adds flashcards with question and answer to a specific collection trough the "Settings wheel"

**Preconditions**

- User is logged into the application

**Main Flow**

1. The user hoovers over a collection that is not public and clicks on the settings wheel
2. The user is shown the settings menu and the user selects "Add new card" button
3. The application displays flashcard creation form
4. User enters a custom question and answer for the flashcard and submits the form by "Add card" button
5. The application validates input and add the flashcard to the specific collection

**Postcondition**

- The flashcard is added to the specific collection.

## 6. TC. Review collection with no flashcards

**Actors**

- Logged-in User
- The aplication

**Description**

This use case describes how the system should display that there are no flashcards.

**Preconditions**

- User is logged into the application
- A collection with no flashcards exists in the user's collection.

**Main Flow**

1. User selects a collection with no flashcards
2. The application displays a message instead of the question indicating the collection is empty

**Postcondition**

- User has reviewed all flashcards in a given collection

## 7. TC. Review Flashcards

**Actors**

- Logged-in User
- The aplication

**Description**

This use case describes how a logged-in user reviews flashcards. The question is shown first and answer is revealed on user's demand.

**Preconditions**

- User is logged into the application

**Main Flow**

1. User selects a collection that is not empty from the "My collections" section
2. The application displays a flashcard question
3. User requests to see the answer or go to the next question
4. The application complies
5. Steps 2 and 3 are repeated until all flashcards in the collection have been reviewed once

**Postcondition**

- User has reviewed all flashcards in a given collection
