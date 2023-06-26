## Phases

### Phase 1: MVP
- React Native app
- Django back-end
- Django admin 
  - interface for event organizers to add their event information
- Static HTML splash page
  - to drive people to the app store to download the app, all
  - to direct organizers to register/login using Django admin

### Phase 2: Web App

If enough traction is made with the functional (if ugly) MVP, then efforts can be made to create a React web app to replace the Django admin, replicate the native experience for web, and generally add to all user experiences. 

- React web app
  - replaces static HTML splash page
  - adds most event functionality of native app onto web platform 
    - (will be able to re-use all React Native app page view and components)
  - adds standard (non-oganizer) user authentication
    - users can bookmark events in web and it would show up on their mobile app
  - replaces Django admin functionality with React forms
  - overall greatly beautifies the experience for event organizer users