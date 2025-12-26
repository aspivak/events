# Disaster Event Polygon Visualizer

This tool fetches disaster event data from **NASA EONET** and **GDACS**, groups them by Country and Event, and provides an interactive web interface to visualize and edit the event polygons.

## Features

- **Data Fetching**: Automates retrieval of disaster events for a specific date.
- **Interactive Map**: Visualize events on a Leaflet.js map.
- **Polygon Editing**: visually edit polygons or modify the WKT (Well-Known Text) directly.
- **Grouping**: Events are organized by Date -> Country -> Event Type.

## Prerequisites

Ensure you have Python 3 installed. You will need the following libraries:

```bash
pip3 install flask requests shapely
```

## Usage

### Web Interface (Recommended)

1. **Start the Server**:
   ```bash
   python3 app.py
   ```
2. **Open your Browser**:
   Navigate to [http://localhost:5000](http://localhost:5000).
3. **Fetch Data**:
   - Pick a date using the calendar picker.
   - Click **Fetch Data**.
4. **Visualize**:
   - Select a `Country` from the dropdown.
   - Select an `Event` to see it on the map.
5. **Edit**:
   - Use the drawing controls on the map (top-left) to edit the polygon.
   - Or, edit the WKT text at the bottom and click "Update Map from Text".

### Standalone Script

You can run the data fetching script independently to generate the `results.json` file.

```bash
python3 disaster_polygons.py --start_date YYYYMMDD
```

## specific API Notes

- **NASA FIRMS**: The script contains placeholders for FIRMS data. To enable it, you must provide a Map Key and implement the specific area logic in `disaster_polygons.py`.
- **Disaster Alert (PDC)**: Access requires a specific API agreement and key, so it is currently a placeholder.
