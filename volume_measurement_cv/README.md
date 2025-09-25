# Volume Measurement Experiment

## Step-by-Step Guide to Set Up the Physical Experiment

1. **Choosing the Measuring Cylinder**: Select a measuring cylinder that is appropriate for the volume of liquid you plan to measure. Ensure it's clearly marked for easy reading.

2. **Camera Setup**: Position your camera at a 90-degree angle to the measuring cylinder to get a clear view of the liquid level. Make sure the camera is stable and can capture images without shaking.

3. **Lighting**: Use consistent, bright lighting to avoid shadows that may affect the image quality. Natural light works well, but if indoors, consider using softbox lights.

4. **Overall Workflow**:
   - Fill the measuring cylinder with a known volume of liquid.
   - Capture images using the camera setup.
   - Process the images to determine the liquid level.
   - Compare measurements with the actual volume to calibrate the system.

## How the Program Works

1. **Calibration**: The program will require initial calibration with known volumes to ensure accuracy. This involves capturing images of known liquid levels and recording their pixel values.

2. **Measurement**: After calibration, the program can measure the liquid volume in real-time by analyzing the captured images.

## Using the Provided Python Script

To use the `measure_volume.py` script:
1. Ensure you have the required libraries installed: OpenCV and pyserial.
2. Connect your scale to the computer via serial.
3. Run the script in your Python environment. Follow the prompts to start measuring.

### Additional Notes
- Make sure to test the setup multiple times to ensure accuracy and repeatability.
- Adjust the camera and lighting as necessary to achieve the best results.