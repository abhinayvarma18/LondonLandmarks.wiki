
***
Welcome to the LondonLandmarks wiki!
This includes the detailed implementation of the project.

**1st Screen (Choose an Option)**
Here user can Opt the option to navigate to different sections of the app.

**2nd Screen (Landmark Screen)**
This screen is fetched from firebase with the landmark node sample as -:
` "id-1" : {`
      .`"address" : "London SW1A 0AA",`
      .`"coordinates" : "51.500729,-0.124625",`
      .`"descriptionText" : "",`
      .`"image_url" : "",`
      .`"title" : "Big Ben"`
    .`}`
App model follows the same structure above as well.

**3rd Screen (Detail of a landmark)**  Description is shown along with the map of the landmark. On click of Directions one custom controller is created to see the suggested places related to the landmark.

**4th Screen (Upload of a landmark)** In this you can custom add some landmark with its details to be visible on the landmark screen(2nd screen).

**5th Screen (Custom locate me screen)** where user can see different map types and locate himself to get directions of different places nearby him/her.
