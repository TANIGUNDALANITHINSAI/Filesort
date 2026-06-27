import os
import shutil
import sys
import platform
import tkinter as tk
from tkinter import ttk, filedialog, messagebox, scrolledtext
import threading
import subprocess
import json

EXTENSION_MAP = {
    "images":        [".jpg", ".jpeg", ".png", ".gif", ".bmp", ".tiff", ".tif", ".webp", ".svg", ".ico", ".heic", ".raw"],
    "videos":        [".mp4", ".mkv", ".avi", ".mov", ".wmv", ".flv", ".webm", ".mpeg", ".mpg", ".3gp"],
    "audio":         [".mp3", ".wav", ".aac", ".flac", ".ogg", ".wma", ".m4a", ".aiff"],
    "documents":     [".pdf", ".txt", ".rtf", ".odt", ".tex", ".md"],
    "words":         [".doc", ".docx", ".dot", ".dotx"],
    "spreadsheets":  [".xls", ".xlsx", ".csv", ".ods", ".xlsm"],
    "presentations": [".ppt", ".pptx", ".odp"],
    "compressed":    [".zip", ".rar", ".7z", ".tar", ".gz", ".bz2", ".xz"],
    "executables":   [".exe", ".msi", ".bat", ".cmd", ".ps1", ".vbs"],
    "code":          [".py", ".js", ".ts", ".html", ".css", ".java", ".cpp", ".c", ".cs",
                      ".php", ".rb", ".go", ".rs", ".swift", ".kt", ".json", ".xml",
                      ".yaml", ".yml", ".sql"],
    "games":         [".iso", ".rom", ".nds", ".gba", ".sav", ".pak", ".vpk", ".unity3d",
                      ".rpgmvp", ".wolf", ".nes", ".snes", ".n64", ".gcm"],
    "fonts":         [".ttf", ".otf", ".woff", ".woff2", ".eot"],
    "ebooks":        [".epub", ".mobi", ".azw", ".azw3", ".fb2"],
    "3d":            [".obj", ".fbx", ".stl", ".blend", ".dae", ".3ds", ".max"],
    "databases":     [".db", ".sqlite", ".mdb", ".accdb"],
}

KNOWN_CATEGORIES = set(EXTENSION_MAP.keys()) | {"others"}


def get_category(extension: str) -> str:
    ext = extension.lower()
    for category, extensions in EXTENSION_MAP.items():
        if ext in extensions:
            return category
    return "others"


def get_unique_path(destination_folder: str, filename: str) -> str:
    destination_path = os.path.join(destination_folder, filename)
    if not os.path.exists(destination_path):
        return destination_path
    base, ext = os.path.splitext(filename)
    counter = 1
    while os.path.exists(destination_path):
        destination_path = os.path.join(destination_folder, f"{base}_{counter}{ext}")
        counter += 1
    return destination_path


def sort_folder(folder_path: str, dry_run: bool = False, log_callback=None) -> dict:
    def log(msg):
        if log_callback:
            log_callback(msg)
        else:
            print(msg)

    results = {"moved": 0, "skipped": 0, "errors": 0}

    if not os.path.exists(folder_path):
        log(f"Error: '{folder_path}' does not exist.")
        return results
    if not os.path.isdir(folder_path):
        log(f"Error: '{folder_path}' is not a folder.")
        return results

    if dry_run:
        log("=== DRY RUN - no files will be moved ===\n")

    for filename in os.listdir(folder_path):
        file_path = os.path.join(folder_path, filename)

        if os.path.isdir(file_path):
            label = "category folder" if filename in KNOWN_CATEGORIES else "directory"
            log(f"  Skipping {label}: {filename}/")
            results["skipped"] += 1
            continue

        _, extension = os.path.splitext(filename)
        category = get_category(extension) if extension else "others"
        destination_folder = os.path.join(folder_path, category)
        destination_path = get_unique_path(destination_folder, filename)
        display_name = os.path.basename(destination_path)
        renamed = f" -> renamed: {display_name}" if display_name != filename else ""

        try:
            if dry_run:
                log(f"  [DRY RUN] {filename} -> {category}/{display_name}{renamed}")
            else:
                os.makedirs(destination_folder, exist_ok=True)
                shutil.move(file_path, destination_path)
                log(f"  Moved: {filename} -> {category}/{display_name}{renamed}")
            results["moved"] += 1
        except Exception as e:
            log(f"  Error moving {filename}: {e}")
            results["errors"] += 1

    action = "Would move" if dry_run else "Moved"
    log(f"\n{'─'*40}")
    log(f"Done! {action} {results['moved']} file(s) | Skipped {results['skipped']} | Errors {results['errors']}")
    return results


def get_mtp_devices_windows() -> list:
    ps_script = r"""
$shell = New-Object -ComObject Shell.Application
$pc = $shell.Namespace(0x11)
$devices = @()
foreach ($item in $pc.Items()) {
    $path = $item.Path
    if ($path -notmatch '^[A-Z]:\\') {
        foreach ($sub in $shell.Namespace($item.Path).Items()) {
            $devices += [PSCustomObject]@{
                Device = $item.Name
                Storage = $sub.Name
                Path = $sub.Path
            }
        }
    }
}
$devices | ConvertTo-Json -Compress
"""
    try:
        result = subprocess.run(
            ["powershell", "-NoProfile", "-NonInteractive", "-Command", ps_script],
            capture_output=True, text=True, timeout=10
        )
        if result.returncode != 0 or not result.stdout.strip():
            return []
        data = json.loads(result.stdout.strip())
        if isinstance(data, dict):
            data = [data]
        devices = []
        for d in data:
            devices.append({
                "label": f"{d['Device']} - {d['Storage']} [Phone/MTP]",
                "path": d["Path"],
                "type": "MTP",
                "device_name": d["Device"],
                "storage_name": d["Storage"],
            })
        return devices
    except Exception:
        return []


def sort_folder_mtp(shell_path: str, dry_run: bool = False, log_callback=None) -> dict:
    def log(msg):
        if log_callback:
            log_callback(msg)
        else:
            print(msg)

    results = {"moved": 0, "skipped": 0, "errors": 0}

    ps_list = f"""
$shell = New-Object -ComObject Shell.Application
$folder = $shell.Namespace('{shell_path}')
if ($folder -eq $null) {{ Write-Error "Cannot open folder"; exit 1 }}
$items = @()
foreach ($item in $folder.Items()) {{
    $items += [PSCustomObject]@{{
        Name = $item.Name
        IsFolder = $item.IsFolder
        Path = $item.Path
    }}
}}
$items | ConvertTo-Json -Compress
"""
    try:
        result = subprocess.run(
            ["powershell", "-NoProfile", "-NonInteractive", "-Command", ps_list],
            capture_output=True, text=True, timeout=15
        )
        if result.returncode != 0:
            log(f"Error reading MTP folder: {result.stderr.strip()}")
            return results
        raw = result.stdout.strip()
        if not raw:
            log("No files found or folder is empty.")
            return results
        items = json.loads(raw)
        if isinstance(items, dict):
            items = [items]
    except Exception as e:
        log(f"Error listing MTP folder: {e}")
        return results

    if dry_run:
        log("=== DRY RUN - no files will be moved ===\n")

    existing_folders = {i["Name"] for i in items if i.get("IsFolder")}

    for item in items:
        name = item["Name"]
        is_folder = item.get("IsFolder", False)

        if is_folder:
            label = "category folder" if name in KNOWN_CATEGORIES else "directory"
            log(f"  Skipping {label}: {name}/")
            results["skipped"] += 1
            continue

        _, extension = os.path.splitext(name)
        category = get_category(extension) if extension else "others"

        if dry_run:
            log(f"  [DRY RUN] {name} -> {category}/")
            results["moved"] += 1
            continue

        if category not in existing_folders:
            ps_mkdir = f"""
$shell = New-Object -ComObject Shell.Application
$folder = $shell.Namespace('{shell_path}')
$folder.NewFolder('{category}')
"""
            subprocess.run(
                ["powershell", "-NoProfile", "-NonInteractive", "-Command", ps_mkdir],
                capture_output=True, timeout=10
            )
            existing_folders.add(category)
            log(f"  Created folder: {category}/")

        dest_path = f"{shell_path}\\{category}"
        ps_move = f"""
$shell = New-Object -ComObject Shell.Application
$src  = $shell.Namespace('{shell_path}')
$dst  = $shell.Namespace('{dest_path}')
$file = $src.ParseName('{name}')
if ($file -ne $null -and $dst -ne $null) {{
    $dst.MoveHere($file, 4)
    Start-Sleep -Milliseconds 500
    Write-Output "OK"
}} else {{
    Write-Error "File or destination not found"
}}
"""
        try:
            mv = subprocess.run(
                ["powershell", "-NoProfile", "-NonInteractive", "-Command", ps_move],
                capture_output=True, text=True, timeout=30
            )
            if "OK" in mv.stdout:
                log(f"  Moved: {name} -> {category}/")
                results["moved"] += 1
            else:
                log(f"  Error moving {name}: {mv.stderr.strip()}")
                results["errors"] += 1
        except Exception as e:
            log(f"  Error moving {name}: {e}")
            results["errors"] += 1

    action = "Would move" if dry_run else "Moved"
    log(f"\n{'─'*40}")
    log(f"Done! {action} {results['moved']} file(s) | Skipped {results['skipped']} | Errors {results['errors']}")
    return results


def get_connected_drives() -> list:
    drives = []
    system = platform.system()

    if system == "Windows":
        import ctypes
        bitmask = ctypes.windll.kernel32.GetLogicalDrives()
        for i in range(26):
            if bitmask & (1 << i):
                letter = chr(65 + i)
                path = f"{letter}:\\"
                try:
                    drive_type = ctypes.windll.kernel32.GetDriveTypeW(path)
                    type_map = {2: "USB/Removable", 3: "Local Disk", 4: "Network Drive", 5: "CD/DVD"}
                    dtype = type_map.get(drive_type, "Unknown")
                    vol_buf = ctypes.create_unicode_buffer(261)
                    ctypes.windll.kernel32.GetVolumeInformationW(path, vol_buf, 261, None, None, None, None, 0)
                    label = vol_buf.value or letter
                    drives.append({"label": f"{label} ({letter}:) [{dtype}]", "path": path, "type": dtype})
                except Exception:
                    drives.append({"label": f"{letter}: [Unknown]", "path": path, "type": "Unknown"})
        mtp = get_mtp_devices_windows()
        drives.extend(mtp)

    elif system == "Darwin":
        volumes = "/Volumes"
        for name in os.listdir(volumes):
            path = os.path.join(volumes, name)
            if os.path.ismount(path):
                dtype = "External" if name != "Macintosh HD" else "System"
                drives.append({"label": f"{name} [{dtype}]", "path": path, "type": dtype})

    elif system == "Linux":
        try:
            with open("/proc/mounts") as f:
                for line in f:
                    parts = line.split()
                    if len(parts) < 2:
                        continue
                    device, mount = parts[0], parts[1]
                    if any(mount.startswith(p) for p in ["/media", "/run/media", "/mnt"]):
                        name = os.path.basename(mount)
                        drives.append({"label": f"{name} [{device}]", "path": mount, "type": "Removable"})
        except Exception:
            pass
        drives.append({"label": "Home Directory", "path": os.path.expanduser("~"), "type": "Local"})

    return drives


class FileSorterApp:
    def __init__(self, root):
        self.root = root
        self.root.title("File Sorter")
        self.root.geometry("740x600")
        self.root.resizable(True, True)
        self.root.configure(bg="#1e1e2e")
        self._drives = []
        self._selected_drive = None
        self._build_styles()
        self._build_ui()
        self._refresh_devices()

    def _build_styles(self):
        style = ttk.Style()
        style.theme_use("clam")
        bg = "#1e1e2e"; panel = "#2a2a3d"; accent = "#7c6af7"
        accent2 = "#9b8dff"; fg = "#cdd6f4"; subtle = "#6c7086"
        entry = "#313244"; select = "#45475a"

        style.configure("TFrame",          background=bg)
        style.configure("Panel.TFrame",    background=panel)
        style.configure("TLabel",          background=bg,    foreground=fg,     font=("Segoe UI", 10))
        style.configure("Header.TLabel",   background=bg,    foreground=fg,     font=("Segoe UI", 16, "bold"))
        style.configure("Sub.TLabel",      background=bg,    foreground=subtle, font=("Segoe UI", 9))
        style.configure("Panel.TLabel",    background=panel, foreground=fg,     font=("Segoe UI", 10))
        style.configure("PanelSub.TLabel", background=panel, foreground=subtle, font=("Segoe UI", 9))
        style.configure("Warn.TLabel",     background=panel, foreground="#f9e2af", font=("Segoe UI", 9))

        style.configure("Accent.TButton",
            background=accent, foreground="#ffffff",
            font=("Segoe UI", 10, "bold"), padding=(14, 7), relief="flat")
        style.map("Accent.TButton",
            background=[("active", accent2), ("pressed", "#5b52c9")])
        style.configure("Ghost.TButton",
            background=panel, foreground=fg,
            font=("Segoe UI", 10), padding=(10, 7), relief="flat")
        style.map("Ghost.TButton", background=[("active", select)])
        style.configure("TCheckbutton", background=bg, foreground=fg, font=("Segoe UI", 10))
        style.map("TCheckbutton", background=[("active", bg)])
        style.configure("TCombobox",
            fieldbackground=entry, background=panel,
            foreground=fg, selectbackground=select, font=("Segoe UI", 10))

        self.c = {"bg": bg, "panel": panel, "accent": accent,
                  "fg": fg, "subtle": subtle, "entry": entry, "select": select}

    def _build_ui(self):
        c = self.c

        hdr = ttk.Frame(self.root)
        hdr.pack(fill="x", padx=20, pady=(18, 0))
        ttk.Label(hdr, text="File Sorter", style="Header.TLabel").pack(side="left")
        ttk.Label(hdr, text="   Organize files on any connected device", style="Sub.TLabel").pack(side="left", pady=(6, 0))
        ttk.Separator(self.root).pack(fill="x", padx=20, pady=12)

        dev = ttk.Frame(self.root, style="Panel.TFrame", padding=14)
        dev.pack(fill="x", padx=20, pady=(0, 10))
        top = ttk.Frame(dev, style="Panel.TFrame")
        top.pack(fill="x")
        ttk.Label(top, text="Connected Device / Drive", style="Panel.TLabel",
                  font=("Segoe UI", 10, "bold")).pack(side="left")
        ttk.Button(top, text="Refresh", style="Ghost.TButton",
                   command=self._refresh_devices).pack(side="right")
        self.device_var = tk.StringVar()
        self.device_combo = ttk.Combobox(dev, textvariable=self.device_var,
                                          state="readonly", font=("Segoe UI", 10))
        self.device_combo.pack(fill="x", pady=(8, 4))
        self.device_combo.bind("<<ComboboxSelected>>", self._on_device_select)

        self.mtp_hint = ttk.Label(dev,
            text="Phone detected via MTP. Make sure it's unlocked and set to File Transfer mode.",
            style="Warn.TLabel", wraplength=640)

        fld = ttk.Frame(self.root, style="Panel.TFrame", padding=14)
        fld.pack(fill="x", padx=20, pady=(0, 10))
        ttk.Label(fld, text="Folder to Sort", style="Panel.TLabel",
                  font=("Segoe UI", 10, "bold")).pack(anchor="w")
        row = ttk.Frame(fld, style="Panel.TFrame")
        row.pack(fill="x", pady=(8, 0))
        self.folder_var = tk.StringVar()
        tk.Entry(row, textvariable=self.folder_var,
                 bg=c["entry"], fg=c["fg"], insertbackground=c["fg"],
                 relief="flat", font=("Segoe UI", 10), bd=0
                 ).pack(side="left", fill="x", expand=True, ipady=6, padx=(0, 8))
        ttk.Button(row, text="Browse...", style="Ghost.TButton",
                   command=self._browse_folder).pack(side="right")

        opt = ttk.Frame(self.root)
        opt.pack(fill="x", padx=20, pady=(0, 10))
        self.dry_run_var = tk.BooleanVar(value=False)
        ttk.Checkbutton(opt, text="Dry Run  (preview only - no files will be moved)",
                        variable=self.dry_run_var).pack(side="left")

        btn = ttk.Frame(self.root)
        btn.pack(fill="x", padx=20, pady=(0, 12))
        ttk.Button(btn, text="Sort Files", style="Accent.TButton",
                   command=self._run_sort).pack(side="left")
        ttk.Button(btn, text="Clear Log", style="Ghost.TButton",
                   command=self._clear_log).pack(side="left", padx=(8, 0))

        log_frame = ttk.Frame(self.root, style="Panel.TFrame", padding=10)
        log_frame.pack(fill="both", expand=True, padx=20, pady=(0, 16))
        ttk.Label(log_frame, text="Activity Log", style="PanelSub.TLabel").pack(anchor="w")
        self.log_box = scrolledtext.ScrolledText(
            log_frame, bg=c["entry"], fg=c["fg"],
            font=("Consolas", 9), relief="flat", bd=0,
            insertbackground=c["fg"], wrap="word"
        )
        self.log_box.pack(fill="both", expand=True, pady=(6, 0))
        self.log_box.config(state="disabled")

    def _refresh_devices(self):
        self._log("Scanning for devices...")
        def scan():
            self._drives = get_connected_drives()
            labels = [d["label"] for d in self._drives] + ["Browse manually..."]
            def update():
                self.device_combo["values"] = labels
                if labels:
                    self.device_combo.current(0)
                    self._on_device_select()
                self._log(f"Found {len(self._drives)} device(s).\n")
            self.root.after(0, update)
        threading.Thread(target=scan, daemon=True).start()

    def _on_device_select(self, event=None):
        selected = self.device_var.get()
        if selected == "Browse manually...":
            self._browse_folder()
            return
        for d in self._drives:
            if d["label"] == selected:
                self._selected_drive = d
                self.folder_var.set(d["path"])
                if d.get("type") == "MTP":
                    self.mtp_hint.pack(fill="x", pady=(4, 0))
                else:
                    self.mtp_hint.pack_forget()
                break

    def _browse_folder(self):
        start = self.folder_var.get() or "/"
        if self._selected_drive and self._selected_drive.get("type") == "MTP":
            start = os.path.expanduser("~")
        path = filedialog.askdirectory(title="Select folder to sort", initialdir=start)
        if path:
            self.folder_var.set(path)
            self._selected_drive = None

    def _run_sort(self):
        folder = self.folder_var.get().strip()
        if not folder:
            messagebox.showwarning("No folder", "Please select a folder to sort.")
            return
        dry_run = self.dry_run_var.get()
        is_mtp = self._selected_drive and self._selected_drive.get("type") == "MTP"

        self._log(f"{'─'*40}")
        self._log(f"{'DRY RUN' if dry_run else 'Sorting'} ({'MTP/Phone' if is_mtp else 'filesystem'}): {folder}\n")

        def worker():
            if is_mtp:
                sort_folder_mtp(folder, dry_run=dry_run, log_callback=self._log)
            else:
                sort_folder(folder, dry_run=dry_run, log_callback=self._log)

        threading.Thread(target=worker, daemon=True).start()

    def _log(self, msg: str):
        def _write():
            self.log_box.config(state="normal")
            self.log_box.insert("end", msg + "\n")
            self.log_box.see("end")
            self.log_box.config(state="disabled")
        self.root.after(0, _write)

    def _clear_log(self):
        self.log_box.config(state="normal")
        self.log_box.delete("1.0", "end")
        self.log_box.config(state="disabled")


if __name__ == "__main__":
    root = tk.Tk()
    FileSorterApp(root)
    root.mainloop()
