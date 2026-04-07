* **The .json files for the solar systems must be in:**  data/<your_addon>/solar_systems/<your_solar_system>.json.

* The namespace <your_addon> and the name <your_solar_system> **must be the same as the ones specified in Ad Astra's own system**, inside the "planets" folder, in the <planet>.json file.

* **For registering planets and moons, use the system already included in base Ad Astra.** See their [wiki](https://ad-astra.terrarium.wiki/datapack.html) for documentation.

* **If there is no planet file specifying the id of your new solar system, the game won't render the solar system, and it won't appear in the selection menu.**

* Guarantee that your .json is a valid .json!

* For testing new additions and/or modifications I recommend using Ad Astra's own command for calling the map:

 ``/adastra planets``

* Here is an example datapack that using this framework: [example](https://github.com/LittleWindow/Ad_Astra_Planet_Screen_Expanded/tree/examples/examples)


***



**JSON FIELDS** - `This is an exemple, .jsons don't allow commenting like this, remove the comments if you are going to try and use this as base.`

```json
{  
  "id": "ad_astra:proxima_centauri",  //The id of the system (must match the id of the system in the corresponding planets jsons).
  "sun_texture": "ad_astra:textures/environment/blue_sun.png",  //The texture of the object in the center/sun.
  "sun_size": 18,                     //The size of the sun.
  "sun_dimension": "",                      //Optional field, this is here if, for some reason, you have it.
  "orbiting_objects": [              //List of orbiting objects.
    {  
      "dimension": "",               //Dimension of the planet, can be left empty if it's not accessible.
      "texture": "ad_astra:textures/environment/vicinus.png",     //Texture path of the planet.
      "size": 14,                    //Size of the planet.
      "distance": 13,                //Distance of the planet to the sun.
      "time": 72.8,                  //Time in seconds the planet takes to make a full orbit around the sun. If negative, will rotate counterclockwise.
      "circle_color": "#008080",     //Hexcode for the color of the orbiting circle.
      "extra_objects": [             //List of objects/moons orbiting the planet, can be left empty.
        {  
          "dimension": "ad_astra:glacio",  //Dimension of the moon.
          "texture": "ad_astra:textures/environment/glacio.png",  //Texture of the moon.
          "size": 9,     //Size of the moon.
          "distance": 4,  //Distance of the moon to the planet.
          "time": 5.46,   //Time in seconds the moon takes to make a full orbit around the planet. If negative, will rotate counterclockwise.
          "circle_color": "#008080"  //Hexcode for the color of the orbiting circle.
        }  
      ]  
    }  
  ]  
}
```

* The "dimension" field is used by the "selected overlay" system to know which planet the player selected, if it doesn't match the one in the planet .json, the overlay won't appear.











