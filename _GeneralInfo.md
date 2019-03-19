## simplex noise 
- fewer directional artifacts
- higher dimensions
- lower computational
than perlin noise
- designed by Ken Perlin (also designed perlin noise)
patent info -> https://patents.google.com/patent/US6867776

- gives for the input x,y,z and a seed a value between -1 and 1
- even when the x,y,z values change the generated value will (match) to others because of the same seed

## chunk controller
- gets chunksize that should be rednered
- loop over them to generate chunks
- knows player position to spawn chunks in player area

- after chunk genraten / marching cubes alg. -> generates a unity prefab and attach the given mesh to it 

## chunk
- has a chunk size
- loop over each of the 3 axis an generate a simplex noise value
- stores the generatd values and give it back as one -> give the values to marching cubes