# GPT Image Mask Editor

Select a rectangular region, describe the change, and generate an edited image using [GPT Image 2.6 via CometAPI](https://www.cometapi.com/models/openai/gpt-image-2-6/?utm_source=google&utm_medium=github&utm_campaign=bom).

The script creates a mask with a transparent edit region and asks the model to preserve the surrounding image. Masks guide generation; exact preservation of pixels outside the selected region is not guaranteed.

## What it does

- Loads a local image
- Converts a pixel-coordinate box into an editing mask
- Sends the image, mask, and instruction to the edits endpoint
- Saves the mask and generated image

## Setup

Requires Python 3.9+ and a CometAPI key.

```bash
pip install openai pillow
export COMETAPI_KEY="your_key_here"
```

Save the script below as `edit.py`.

## Run

The box uses `left,top,right,bottom` coordinates in pixels, measured from the image’s top-left corner. Right and bottom are exclusive.

```bash
python edit.py photo.png --box 420,300,780,620 "replace the mug with a glass of iced coffee"
```

The script writes:

- `mask.png`: transparent inside the selected region
- `edited.png`: the generated result

Use a different output directory for additional edits:

```bash
python edit.py photo.png --box 420,300,780,620 \
  --output-dir coffee-edit \
  "replace the mug with a glass of iced coffee"
```

## Script (`edit.py`)

```python
import argparse
import base64
import io
import os
import pathlib

from PIL import Image, ImageDraw, ImageOps
from openai import OpenAI

DEFAULT_MODEL = "gpt-image-2.6-sunburst"


def parse_box(value):
    try:
        coordinates = tuple(int(item.strip()) for item in value.split(","))
    except ValueError as error:
        raise argparse.ArgumentTypeError(
            "box coordinates must be integers"
        ) from error

    if len(coordinates) != 4:
        raise argparse.ArgumentTypeError(
            "use left,top,right,bottom"
        )

    return coordinates


def main():
    parser = argparse.ArgumentParser(
        description="Edit a rectangular image region using a mask."
    )
    parser.add_argument("image", type=pathlib.Path)
    parser.add_argument("instruction")
    parser.add_argument("--box", required=True, type=parse_box)
    parser.add_argument(
        "--model",
        default=DEFAULT_MODEL,
        help="model ID supported by your CometAPI endpoint",
    )
    parser.add_argument(
        "--output-dir",
        type=pathlib.Path,
        default=pathlib.Path("."),
    )
    args = parser.parse_args()

    api_key = os.environ.get("COMETAPI_KEY")
    if not api_key:
        parser.error("set COMETAPI_KEY before running")

    if not args.instruction.strip():
        parser.error("instruction must not be empty")

    with Image.open(args.image) as original:
        image = ImageOps.exif_transpose(original).convert("RGBA")

    left, top, right, bottom = args.box
    width, height = image.size

    if not (0 <= left < right <= width and 0 <= top < bottom <= height):
        parser.error(
            f"box must fit inside the {width}x{height} image "
            "and have positive width and height"
        )

    args.output_dir.mkdir(parents=True, exist_ok=True)
    mask_path = args.output_dir / "mask.png"
    output_path = args.output_dir / "edited.png"

    for destination in (mask_path, output_path):
        if destination.resolve() == args.image.resolve():
            parser.error("output paths must not overwrite the source image")
        if destination.exists():
            parser.error(
                f"{destination} already exists; choose a new --output-dir"
            )

    # Opaque pixels are preserved; transparent pixels identify the edit area.
    mask = Image.new("RGBA", image.size, (0, 0, 0, 255))
    ImageDraw.Draw(mask).rectangle(
        (left, top, right - 1, bottom - 1),
        fill=(0, 0, 0, 0),
    )

    source_buffer = io.BytesIO()
    image.save(source_buffer, format="PNG")

    mask_buffer = io.BytesIO()
    mask.save(mask_buffer, format="PNG")
    mask.save(mask_path)

    with OpenAI(
        base_url="https://api.cometapi.com/v1",
        api_key=api_key,
        timeout=240,
        max_retries=0,
    ) as client:
        result = client.images.edit(
            model=args.model,
            image=(
                "source.png",
                source_buffer.getvalue(),
                "image/png",
            ),
            mask=(
                "mask.png",
                mask_buffer.getvalue(),
                "image/png",
            ),
            prompt=(
                f"{args.instruction.strip()}\n\n"
                "Edit only the transparent region of the mask. "
                "Preserve everything outside that region, including "
                "composition, lighting, perspective, and visible details."
            ),
        )

    if not result.data:
        raise RuntimeError("The API returned no image.")

    encoded = result.data[0].b64_json
    if not encoded:
        raise RuntimeError(
            "The API returned no base64 image. Check the endpoint's "
            "supported response format."
        )

    image_bytes = base64.b64decode(encoded, validate=True)
    with Image.open(io.BytesIO(image_bytes)) as edited:
        edited.save(output_path, format="PNG")

    print(f"Saved mask: {mask_path}")
    print(f"Saved image: {output_path}")


if __name__ == "__main__":
    main()
```

## Tips

- Include a little space around the object so nearby shadows and reflections can change.
- Describe the replacement’s material, color, size, and lighting.
- Inspect the whole result for unintended changes.
- Start each new attempt from the original image when you want to avoid accumulating changes.

## Notes

- The image and mask have matching dimensions automatically.
- Coordinates apply to the image after its orientation metadata is applied.
- The script uploads your image and mask to CometAPI.
- Confirm the model ID, mask support, image limits, and current pricing before running. Use `--model` if your endpoint requires a different model ID.
- Automatic API retries are disabled. Check request status before manually retrying a timed-out request, since it may already have been processed.

## Links

- [GPT Image 2.6 model details and pricing](https://www.cometapi.com/models/openai/gpt-image-2-6/?utm_source=google&utm_medium=github&utm_campaign=bom)
- [CometAPI documentation](https://apidoc.cometapi.com)

## License

MIT. Add a `LICENSE` file containing the full MIT license text.

*Disclosure: links to CometAPI may be affiliate links.*
