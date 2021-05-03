# Project 1 Proposal:

Our application will use the dominant colors for a specific user photo that is returned from the Google vision API. We will then use that data to populate a set of images with these dominant colors in order to display a repeated theme in the images available in the user's profile.

In addition, if time allows, we will allow the user to add a tag to refine the results displayed. For example, they can add the tag "flowers" and photos relevant to that tag will be displayed.

The User Interface for application will be similar to the following mock up.

![image](https://user-images.githubusercontent.com/79665183/116330345-2ac3e380-a782-11eb-9a07-36db54cfd186.png)

## Facebook API call:

{

  "id": "407677310629056",

  "name": "Alasply Attia"

  "photos": {

     "data": [

          {

            "created_time": "09,08,2019,13:21:06"

            "name": "New York"

            "id": "1947162983028"

          }

}


## Return JSON array:

{

   "link":" https://www.facebook.com/photo.php?fbid=1947162983028&set=pb.100041603705764.-2207520000..&type=3"

   "id": "1947162983028"

}


## Request Google API


{

  "requests": [

    {

      "features": [
                    {

                       "maxResults": 50,

                       "type": "IMAGE_PROPERTIES"

                    },

                  ]
    }
}


## Return API response


"dominantColors": {

      "colors": [

        {

          "color": {

            "blue": 90,

            "green": 177,

            "red": 237

          },

          "hex": "EDB15A",

          "percent": 27.543246873175065,

          "percentRounded": 28,

          "pixelFraction": 0.024436686,

          "rgb": "237, 177, 90",

          "score": 0.18218341

        },

        {

          "color": {

            "blue": 165,

            "green": 195,

            "red": 212

          },

          "hex": "D4C3A5",

          "percent": 12.16852625962376,

          "percentRounded": 12,

          "pixelFraction": 0.027504496,

          "rgb": "212, 195, 165",

          "score": 0.0804881

        },

        {

          "color": {

            "blue": 83,

            "green": 114,

            "red": 131

          },

          "hex": "837253",

          "percent": 8.523418570915647,

          "percentRounded": 9,

          "pixelFraction": 0.054268487,

          "rgb": "131, 114, 83",

          "score": 0.05637772

        }


## Entities saved in Data Store

{

  "user_id": "407677310629056",

  "picture_id": "1947162983028",

   "colors": [
               {
                  "dominant_hex": "EDB15A"
                  "percent": "27.543246873175065"
               },
               {
                  "dominant_hex": "9AA65E"
                  "percent": "12.16852625962376"
               },
                  "dominant_hex": "F0E2C9"
                  "percent": "7.7640859685779136"
               }
    ]
}


### Process the data
We have to make the top 3 hex colors percentages to add up to 100 so that we can use it in the API.

![image](https://user-images.githubusercontent.com/79665183/116899383-17d76600-abfd-11eb-90ca-321b54d3ac66.png)






