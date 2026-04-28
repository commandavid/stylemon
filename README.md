
# Hi there! :)
## I do not own the resources used to patch up this project. 

The database of pokemon (pokemon-forms.yaml) comes from this wonderful repo:

- https://github.com/pokemondb/database

The model used for clothing recognition comes from ailia models:

- https://github.com/ailia-ai/ailia-models/tree/master/deep_fashion

The sprites that appear next to the image are fetched using the api from:

- https://pokeapi.co

# How to use

Clone the repository, then run the notebook to check packages that need to be downloaded. 
When run, the model should be added to the folder.

To change the image, copy it to the folder where the project is located and rename it to "input.jpg", replacing the current one. 

# Example
<div>
  <div>
      <img src="input.jpg" alt="input" width="300"/>
      <p>INPUT IMAGE</p>
      <img src="output.png" alt="output" width="700"/>
      <p>OUTPUT IMAGE</p> 
  </div>
</div>

# How does it work

This notebook works in four main blocks:
- Clothes detection in image (ailia model)
- Parametrization of clothing pieces
- Pokemon database filtering (pokemondb)
- Sprite fetching via API (pokeapi)

With the help of the model the clothes are detected in the image, recording the position in pixels. 
Then, four parameters are obtained: 

  - Color (Mean main color of each of the two biggest pieces of clothing, without repetition. If all colors are the same, the same color is used twice)
  - Height (Relation between image height and the height of the boxes created for the pieces of clothing)
  - Weight (Relation between immage size and the total area of the boxes created for the pieces of clothing)
  - Complexity (Depends on the amount of pieces of clothing detected)

With these parameters, the database is filtered down to a small sample of pokemon that fit the search criteria, from which one is selected at random.
This process is repeated until the team is completed (without repetition)
Finally, the sprites of the pokemon that were selected are displayed next to the analyzed image.

## Program Data Output For the example given in the previous section: 

- Item 1 (top): Colors detected - ['red', 'pink'] (confidences: [np.float64(0.95), np.float64(0.93)])
- Item 2 (pants): Colors detected - ['teal', 'green'] (confidences: [np.float64(0.84), np.float64(0.83)])
- Item 3 (footwear): Colors detected - ['pink', 'black'] (confidences: [np.float64(0.91), np.float64(0.89)])
- Item 4 (footwear): Colors detected - ['pink', 'black'] (confidences: [np.float64(0.92), np.float64(0.88)])
- Top Group 1: GrupoE (49.8%)
- Top Group 2: GrupoB (46.2%)
- Height Factor: 0.641
- Weight Factor: 0.241
- Complexity: 0.4
- Pokémon Team: ['drizzile', 'corvisquire', 'riolu', 'kommo-o', 'fletchinder', 'flaaffy']
