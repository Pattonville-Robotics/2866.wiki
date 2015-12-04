# Autonomous List

Each autonomous has a Red and a Blue variant, with angles reflected. We use a `CommonAutonomous` class to store actions that we do multiple times, so if we change one value, every autonomous is updated with the corrected value. This drastically reduces time to code a specific autonomous and makes the overall code more streamlined and harder to confuse.

Name | Function | Expected Points
---- | -------- | ---------------
Bucket-Mountain-1 | Starts in the middle of the empty wall and travels along the border. Dumps the climbers into the bucket and then scales the mountain. | 30 points
Bucket-Mountain-2 | Starts on the right edge of the square on the mountain side of the empty wall and travels along the border. Dumps the climbers into the bucket and then scales the mountain. | 30 points
Bucket-Mountain-3 | Starts at a 45° on the far end of the empty wall and travels along the border. Dumps the climbers into the bucket and then scales the mountain. | 30 points
Bucket-Park-1 | Starts at the same position as Bucket-Mountain 1, in the middle of the square. Travels along border, dumps climbers into bucket, parks in the floor goal. | 25 points
Bucket-Park-2 | Starts at the same position as Bucket-Mountain 2, on the right of the square. Travels along border, dumps climbers into bucket, parks in the floor goal. | 25 points