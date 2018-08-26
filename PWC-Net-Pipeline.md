# Running the PWCNet training pipeline

## Creating a TFRecord optical flow dataset

1.  Download a dataset (i.e. Sintel or FlyingChairs).

2.  Organize the files into the following format:

    For [Sintel](http://sintel.is.tue.mpg.de/downloads) this might look like:
    ```
    training_dataset
        clean
            alley_1
                image_0000.png
                ...
            alley_2
            ...
            temple_3
        flow
            alley_1
                flow_0000.flo
                ...
            alley_2
            ...
            temple_3
    ```
    
    For [FlyingChairs](https://lmb.informatik.uni-freiburg.de/resources/datasets/FlyingChairs.en.html) this might look like:
    ```
    training_dataset
        data
            00000_img1.ppm
            00000_img2.ppm
            00000_flow.flo
            00001_img1.ppm
            00001_img2.ppm
            00001_flow.flo
            ...
    ```
    
    For [FlyingThings](https://lmb.informatik.uni-freiburg.de/resources/datasets/SceneFlowDatasets.en.html) this might look like:
    ```
    training_dataset
        frames
            TEST
            TRAIN
                <set>
                    <clip>
                        left
                            0000.png
                            ...
                        right
        optical_flow
            TEST
            TRAIN
                <set>
                    <clip>
                        into_future
                            left
                                OpticalFlowIntoFuture_0000_L.pfm
                                ...
                            right
                        into_past
    ```
    
3.  Run the following command from the project root directory:

    For Sintel:
    ```
    python -m mains.create_flow_dataset --directory="<path>/<to>/<training_dataset>" --num_validation=100 --shard_size=1 --data_source="sintel"
    ```
    
    For FlyingChairs:
    ```
    python -m mains.create_flow_dataset --directory="<path>/<to>/<training_dataset>" --num_validation=100 --shard_size=1 --data_source="flyingchairs"
    ```
    
    For FlyingThings:
    ```
    python -m mains.create_flow_dataset --directory="<path>/<to>/<training_dataset>" --num_validation=100 --shard_size=1 --data_source="flyingthings"
    ```

4.  Expected output should be:

    ```
    <training_dataset_directory>
        ...
        0_flowdataset_train.tfrecords
        ...
        n_flowdataset_train.tfrecords
        
        0_flowdataset_valid.tfrecords
        ...
        n_flowdataset_valid.tfrecords
    ```
    
## Training a PWCNet

1.  Have your tf records prepared.

2.  Make a copy of mains/configs/train_pwcnet.json and fill in the missing "var" fields.

3.  Run the following command:

    ```
    python -m mains.run_schedule --schedule="mains/configs/train_pwcnet.json"
    ```
    
    Replace the path to the schedule with the one you modified.
    
4.  Launch tensorboard.

    ```
    tensorboard --logdir="<path>/<to>/<checkpoint_output>"
    ```