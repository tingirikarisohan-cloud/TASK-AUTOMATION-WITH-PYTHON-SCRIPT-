import os
import shutil

# ------- CONFIGURE THESE PATHS -------
source_folder = r"/path/to/source_folder"
destination_folder = r"/path/to/destination_folder"
# -------------------------------------

# Create destination folder if it doesn't exist
os.makedirs(destination_folder, exist_ok=True)

# Count moved files
moved_count = 0

# Loop through all files in the source folder
for file_name in os.listdir(source_folder):
    if file_name.lower().endswith(".jpg"):
        src_path = os.path.join(source_folder, file_name)
        dst_path = os.path.join(destination_folder, file_name)

        shutil.move(src_path, dst_path)
        moved_count += 1

print(f"Done! Moved {moved_count} .jpg file(s).")
