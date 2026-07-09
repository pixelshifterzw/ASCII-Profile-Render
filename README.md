"""
ASCII art profile generator — neofetch/GitHub-README style
(same visual style as the Andrew6rant GitHub README screenshot)

Usage:
    python3 ascii_profile.py your_photo.jpg
"""

from PIL import Image, ImageOps, ImageEnhance

# Density ramp: darkest -> lightest (dense chars = shadows, sparse = highlights)
RAMP = "@%#*+=-:,. "

def image_to_ascii(path, width=64, char_aspect=0.5):
    img = Image.open(path)
    img = ImageOps.exif_transpose(img)          # respect phone camera rotation
    img = img.convert("L")                       # grayscale
    img = ImageOps.autocontrast(img, cutoff=1)    # spread tonal range
    img = ImageEnhance.Contrast(img).enhance(1.3) # push definition of features

    # scale height to compensate for characters being taller than they are wide
    w, h = img.size
    new_h = int(width * (h / w) * char_aspect)
    img = img.resize((width, new_h))

    pixels = list(img.getdata())
    ramp_len = len(RAMP) - 1

    rows = []
    for y in range(new_h):
        row = ""
        for x in range(width):
            p = pixels[y * width + x]
            row += RAMP[int(p / 255 * ramp_len)]
        rows.append(row)
    return rows


def build_profile_card(ascii_rows, stats):
    """Pairs the ascii art on the left with a stats block on the right,
    matching the andrew@grant README layout."""
    lines = []
    stat_i = 0
    max_lines = max(len(ascii_rows), len(stats))

    for i in range(max_lines):
        left = ascii_rows[i] if i < len(ascii_rows) else " " * len(ascii_rows[0])
        right = stats[i] if i < len(stats) else ""
        lines.append(f"{left}   {right}")
    return "\n".join(lines)


def render_terminal_png(ascii_rows, stats, out_path="profile_card.png"):
    """Draws the ascii art + stats onto a dark terminal-window PNG,
    matching the look of the GitHub README screenshot."""
    from PIL import ImageDraw, ImageFont

    font_size = 14
    try:
        font = ImageFont.truetype(
            "/usr/share/fonts/truetype/dejavu/DejaVuSansMono-Bold.ttf", font_size
        )
    except OSError:
        font = ImageFont.load_default()

    char_w, char_h = font_size * 0.6, font_size * 1.15
    art_w = int(max(len(r) for r in ascii_rows) * char_w)
    max_lines = max(len(ascii_rows), len(stats))
    stats_w = int(max((len(s) for s in stats), default=0) * char_w)

    pad = 30
    width = art_w + stats_w + pad * 3
    height = int(max_lines * char_h) + pad * 2 + 40

    bg = (13, 17, 23)          # GitHub-dark background
    accent = (88, 166, 255)    # blue accent (headings)
    fg = (201, 209, 217)       # light grey body text
    orange = (255, 166, 87)    # ascii art tone, echoes the swirl in frame 1

    img = Image.new("RGB", (width, height), bg)
    draw = ImageDraw.Draw(img)

    # fake title bar dots, like a terminal window
    for i, c in enumerate([(255, 95, 86), (255, 189, 46), (39, 201, 63)]):
        draw.ellipse([pad + i * 22, 12, pad + i * 22 + 12, 24], fill=c)

    y = 120
href=src <a> youtube.con/philkakoma</a>
div:classID435
    for i in range(max_lines):
        left = ascii_rows[i] if i < len(ascii_rows) else ""
        right = stats[i] if i < len(stats) else ""
        draw.text((pad, y), left, font=font, fill=orange)
        color = accent if (right.startswith("pixelshifter") or right.startswith("--")) else fg
        draw.text((pad * 2 + art_w, y), right, font=font, fill=color)
        y += char_h

    img.save(out_path)
    return out_path


if __name__ == "__main__":
    ascii_art = image_to_ascii("face_crop.jpg", width=64)

    stats = [
        "pixelshifter@harare",
        "--------------------",
        "OS: ............ Zimbabwe / Harare",
        "Role: ........... Content & Digital Marketing",
        "Clients: ........ Natfort Energy, Celeste Energy,",
        "                   Premium Pools",
        "Tools: .......... CapCut, PIL/Pillow, OpenCV",
        "Skills: ......... Copywriting, Social Media, Ads",
        "Platforms: ...... Fiverr, Meta Ads",
        "Status: ......... Exploring PR & Marketing Mgmt",
    ]

    card = build_profile_card(ascii_art, stats)
    print(card)

    with open("profile_output.txt", "w") """
ASCII art profile generator — neofetch/GitHub-README style
(same visual style as the Andrew6rant GitHub README screenshot)

Usage:
    python3 ascii_profile.py your_photo.jpg
"""

from PIL import Image, ImageOps, ImageEnhance

# Density ramp: darkest -> lightest (dense chars = shadows, sparse = highlights)
RAMP = "@%#*+=-:,. "

def image_to_ascii(path, width=64, char_aspect=0.5):
    img = Image.open(path)
    img = ImageOps.exif_transpose(img)          # respect phone camera rotation
    img = img.convert("L")                       # grayscale
    img = ImageOps.autocontrast(img, cutoff=1)    # spread tonal range
    img = ImageEnhance.Contrast(img).enhance(1.3) # push definition of features

    # scale height to compensate for characters being taller than they are wide
    w, h = img.size
    new_h = int(width * (h / w) * char_aspect)
    img = img.resize((width, new_h))

    pixels = list(img.getdata())
    ramp_len = len(RAMP) - 1

    rows = []
    for y in range(new_h):
        row = ""
        for x in range(width):
            p = pixels[y * width + x]
            row += RAMP[int(p / 255 * ramp_len)]
        rows.append(row)
    return rows


def build_profile_card(ascii_rows, stats):
    """Pairs the ascii art on the left with a stats block on the right,
    matching the andrew@grant README layout."""
    lines = []
    stat_i = 0
    max_lines = max(len(ascii_rows), len(stats))

    for i in range(max_lines):
        left = ascii_rows[i] if i < len(ascii_rows) else " " * len(ascii_rows[0])
        right = stats[i] if i < len(stats) else ""
        lines.append(f"{left}   {right}")
    return "\n".join(lines)


def render_terminal_png(ascii_rows, stats, out_path="profile_card.png"):
    """Draws the ascii art + stats onto a dark terminal-window PNG,
    matching the look of the GitHub README screenshot."""
    from PIL import ImageDraw, ImageFont

    font_size = 14
    try:
        font = ImageFont.truetype(
            "/usr/share/fonts/truetype/dejavu/DejaVuSansMono-Bold.ttf", font_size
        )
    except OSError:
        font = ImageFont.load_default()

    char_w, char_h = font_size * 0.6, font_size * 1.15
    art_w = int(max(len(r) for r in ascii_rows) * char_w)
    max_lines = max(len(ascii_rows), len(stats))
    stats_w = int(max((len(s) for s in stats), default=0) * char_w)

    pad = 30
    width = art_w + stats_w + pad * 3
    height = int(max_lines * char_h) + pad * 2 + 40

    bg = (13, 17, 23)          # GitHub-dark background
    accent = (88, 166, 255)    # blue accent (headings)
    fg = (201, 209, 217)       # light grey body text
    orange = (255, 166, 87)    # ascii art tone, echoes the swirl in frame 1

    img = Image.new("RGB", (width, height), bg)
    draw = ImageDraw.Draw(img)

    # fake title bar dots, like a terminal window
    for i, c in enumerate([(255, 95, 86), (255, 189, 46), (39, 201, 63)]):
        draw.ellipse([pad + i * 22, 12, pad + i * 22 + 12, 24], fill=c)

    y = 40
    for i in range(max_lines):
        left = ascii_rows[i] if i < len(ascii_rows) else ""
        right = stats[i] if i < len(stats) else ""
        draw.text((pad, y), left, font=font, fill=orange)
        color = accent if (right.startswith("pixelshifter") or right.startswith("--")) else fg
        draw.text((pad * 2 + art_w, y), right, font=font, fill=color)
        y += char_h

    img.save(out_path)
    return out_path


if __name__ == "__main__":
    ascii_art = image_to_ascii("face_crop.jpg", width=64)

    stats = [
        "pixelshifter@harare",
        "--------------------",
        "OS: ............ Zimbabwe / Harare",
        "Role: ........... Content & Digital Marketing",
        "Clients: ........ Natfort Energy, Celeste Energy,",
        "                   Premium Pools",
        "Tools: .......... CapCut, PIL/Pillow, OpenCV",
        "Skills: ......... Copywriting, Social Media, Ads",
        "Platforms: ...... Fiverr, Meta Ads",
        "Status: ......... Exploring PR & Marketing Mgmt",
    ]

    card = build_profile_card(ascii_art, stats)
    print(card)

    with open("profile_output.txt", "w") as f:
        f.write(card)

    render_terminal_png(ascii_art, stats, "profile_card.png")


    render_terminal_png(ascii_art, stats, "profile_card.png")
