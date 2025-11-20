Commands
========

The Makefile contains the central entry points for common tasks related to this project.

Syncing data to S3
^^^^^^^^^^^^^^^^^^

* `make sync_data_to_s3` will use `aws s3 sync` to recursively sync files in `data/` up to `s3://The goal is to train a deep learning model, most likely a Sequential neural network, to learn temporal and spatial trends in ride demand. The model will analyze factors such as hourly pickup intensity, weekday vs. weekend behavior, and location-specific variations in trip density./data/`.
* `make sync_data_from_s3` will use `aws s3 sync` to recursively sync files from `s3://The goal is to train a deep learning model, most likely a Sequential neural network, to learn temporal and spatial trends in ride demand. The model will analyze factors such as hourly pickup intensity, weekday vs. weekend behavior, and location-specific variations in trip density./data/` to `data/`.
