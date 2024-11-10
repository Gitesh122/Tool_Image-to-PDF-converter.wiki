# Main Directory
## converter.py: Main Python file containing the code.
## icon.ico (optional): Icon for the application.
## images/: Directory where sample images may be stored for testing.
## output/: Directory where the generated PDFs can be stored.

# Algorithm of the Code
 ## Initialization and UI Setup

## Create a tkinter main window and configure its layout.
## Initialize class variables (image_paths, output_pdf_name, etc.).
## Set up UI components (title section, action buttons, image preview, list section, PDF options, status bar, and theme selector).
## Image Selection and Display

## Use filedialog.askopenfilenames to allow users to select image files.
## Store selected file paths in image_paths and display filenames in a Listbox.
## Image Preview

## Bind selection changes in the Listbox to the show_preview method.
## Display a preview of the selected image using PIL (Pillow) for image handling.
## Reordering Images

## Provide buttons for moving images up or down in the list (move_image_up, move_image_down methods).
## Update the Listbox after any change in the image order.
## PDF Conversion

## Validate image selection and output PDF name.
## Use reportlab to create a PDF and insert images page-by-page.
## Save the final PDF file and show a success message.
## Theme Selector

## Provide options to change the application theme (Default, Dark, Light).
## Error Handling

## Include try-except blocks to handle potential errors during image preview and PDF generation.

# Flowchart Representation
+-----------------------------+
| Start                       |
+-----------------------------+
          |
          v
+-----------------------------+
| Initialize UI               |
| - Set up window             |
| - Create widgets            |
+-----------------------------+
          |
          v
+-----------------------------+
| Select Images               |
| - Open file dialog          |
| - Add selected images       |
+-----------------------------+
          |
          v
+-----------------------------+
| Show Preview (on select)    |
| - Display image preview     |
+-----------------------------+
          |
          v
+-----------------------------+
| Reorder Images              |
| - Move up/down buttons      |
| - Update listbox            |
+-----------------------------+
          |
          v
+-----------------------------+
| Convert to PDF              |
| - Validate selection/name   |
| - Generate PDF with images  |
+-----------------------------+
          |
          v
+-----------------------------+
| Display Success/Error       |
+-----------------------------+
          |
          v
+-----------------------------+
| End                         |
+-----------------------------+

