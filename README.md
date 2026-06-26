import os
import shutil
import sys

EXTENSION_MAP = {
    "images": [".jpg", ".jpeg", ".png", ".gif", ".bmp", ".tiff", ".tif", ".webp", ".svg", ".ico", ".heic", ".raw"],
    "videos": [".mp4", ".mkv", ".avi", ".mov", ".wmv", ".flv", ".webm", ".mpeg", ".mpg", ".3gp"],
    "audio": [".mp3", ".wav", ".aac", ".flac", ".ogg", ".wma", ".m4a", ".aiff"],
    "documents": [".pdf", ".txt", ".rtf", ".odt", ".tex", ".md"],
    "words": [".doc", ".docx", ".dot", ".dotx"],
    "spreadsheets": [".xls", ".xlsx", ".csv", ".ods", ".xlsm"],
    "presentations": [".ppt", ".pptx", ".odp"],
    "compressed": [".zip", ".rar", ".7z", ".tar", ".gz", ".bz2", ".xz"],
    "executables": [".exe", ".msi", ".bat", ".cmd", ".ps1", ".vbs"],
    "code": [".py", ".js", ".ts", ".html", ".css", ".java", ".cpp", ".c", ".cs", ".php", ".rb", ".go", ".rs", ".swift", ".kt", ".json", ".xml", ".yaml", ".yml", ".sql"],
    "games": [".iso", ".rom", ".nds", ".gba", ".sav", ".pak", ".vpk", ".unity3d", ".rpgmvp", ".wolf", ".nes", ".snes", ".n64", ".gcm"],
    "fonts": [".ttf", ".otf", ".woff", ".woff2", ".eot"],
    "ebooks": [".epub", ".mobi", ".azw", ".azw3", ".fb2"],
    "3d": [".obj", ".fbx", ".stl", ".blend", ".dae", ".3ds", ".max"],
    "databases": [".db", ".sqlite", ".mdb", ".accdb"],
}

def get_category(extension):
    ext = extension.lower()
    for category, extensions in EXTENSION_MAP.items():
        if ext in extensions:
            return category
    return "others"

def sort_folder(folder_path):
    if not os.path.exists(folder_path):
        print(f"Error: The folder '{folder_path}' does not exist.")
        sys.exit(1)

    if not os.path.isdir(folder_path):
        print(f"Error: '{folder_path}' is not a folder.")
        sys.exit(1)

    moved_count = 0
    skipped_count = 0

    for filename in os.listdir(folder_path):
        file_path = os.path.join(folder_path, filename)

        if os.path.isdir(file_path):
            continue

        _, extension = os.path.splitext(filename)

        if not extension:
            category = "others"
        else:
            category = get_category(extension)

        destination_folder = os.path.join(folder_path, category)

        if not os.path.exists(destination_folder):
            os.makedirs(destination_folder)
            print(f"Created folder: {category}")

        destination_path = os.path.join(destination_folder, filename)

        if os.path.exists(destination_path):
            base, ext = os.path.splitext(filename)
            counter = 1
            while os.path.exists(destination_path):
                new_name = f"{base}_{counter}{ext}"
                destination_path = os.path.join(destination_folder, new_name)
                counter += 1

        shutil.move(file_path, destination_path)
        print(f"Moved: {filename} -> {category}\\{os.path.basename(destination_path)}")
        moved_count += 1

    print(f"\nDone! Moved {moved_count} file(s). Skipped {skipped_count} item(s).")

if __name__ == "__main__":
    if len(sys.argv) > 1:
        target_folder = sys.argv[1]
    else:
        target_folder = input("Enter the full folder path to sort: ").strip().strip('"')

    sort_folder(target_folder)
