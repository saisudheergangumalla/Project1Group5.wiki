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


For the above example, we will always have p = 100, and a = 27.54, b = 12.16, c = 7.76 a+b+c=47.46 We get the following numbers: 58.02, 25.62, 16.22


## API to Retrieve Images with the Dominant Hex colors

The API we will use is called [TinEye API](https://services.tineye.com/developers/multicolorengine/what_is_multicolorengine). We will utilize the [color_search](https://services.tineye.com/developers/multicolorengine/api_reference/color_search) endpoint. We will use the following, where colors[n] is an array of hex values, and weights[n] is the precentages of the corresponding hex values. The 'metadata' parameter is to look up keywords that will give me more precise images. For this example, the user enters the keyword 'flowers'.

curl https://labs.tineye.com/multicolr/rest/color_search/     \
      -F "colors[0]=EDB15A"                                   \
      -F "colors[1]=9AA65E"                                   \
      -F "colors[2]=F0E2C9"                                   \
      -F "weights[0]=58.02"                                   \
      -F "weights[1]=25.62"                                   \
      -F "weights[2]=16.22"                                   \
      -F "limit=10"                                           \
      -F "metadata='{\"keywords\": \"flowers\"}'"


## TinEye API Response




{
    "count": "11202",
    "status": "ok",
    "error": [],
    "method": "color_search",
    "result": [
        {
            "metadata_score": "0.75",
            "score": "79.80",
            "filepath": "d2/458735597_d292fab063_m.jpg"
        },
        {
            "metadata_score": "0.75",
            "score": "75.20",
            "filepath": "38/2921089679_38aa686a7d_m.jpg"
        },
        {
            "metadata_score": "0.75",
            "score": "74.30",
            "filepath": "f1/3684139480_f1cf89dea3_m.jpg"
        },
        {
            "metadata_score": "0.75",
            "score": "73.60",
            "filepath": "7f/3684138280_7fd048e633_m.jpg"
        },
        {
            "metadata_score": "0.75",
            "score": "72.40",
            "filepath": "60/949458657_601a409a83_m.jpg"
        },
        {
            "metadata_score": "0.75",
            "score": "72.10",
            "filepath": "08/460362670_08548dcf85_m.jpg"
        },
        {
            "metadata_score": "0.75",
            "score": "72.00",
            "filepath": "3f/1099787387_3f964d4d82_m.jpg"
        },
        {
            "metadata_score": "0.75",
            "score": "71.60",
            "filepath": "06/3683330041_068506240c_m.jpg"
        },
        {
            "metadata_score": "0.75",
            "score": "71.50",
            "filepath": "0b/229588702_0bd378eff7_m.jpg"
        },
        {
            "metadata_score": "0.75",
            "score": "71.40",
            "filepath": "22/6816585900_22c46a8657_m.jpg"
        }
    ]
}



To retrive the images, we just append the filepath to https://img.tineye.com/flickr-images/?filepath=labs-flickr-public/images/ to get the images.
Ex. https://img.tineye.com/flickr-images/?filepath=labs-flickr-public/images/d2/458735597_d292fab063_m.jpg this gives the the first image in the result array.







