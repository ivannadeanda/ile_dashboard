This dashboard presents high-resolution environmental characterizations of residential settings across the Atlanta metropolitan area, developed as part of a Master’s thesis. The focus is on quantifying and visualizing two key dimensions of the built and natural environment: “greenness” (vegetation presence) and “built-ness” (urban development intensity).

Home-level 'greenness' and 'built-ness' measures were derived using a U-Net classifier for image segmentation on Google Street View imagery, acquired for all households. This classifier was trained on the Cityscapes Dataset.

Neighborhood-level 'greenness' and 'built-ness' measures were calculated using supervised classification in Google Earth Engine, based on a random forest model trained on manually labeled polygons and AlphaEarth Foundations embeddings.

Together, these measures characterize the environment at each participant's home, allowing for exploration of the relationship between the natural and built environment and microclimates. 