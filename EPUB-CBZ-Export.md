## About

<img src="https://github.com/user-attachments/assets/cb30d2ac-ec67-4960-9ef1-b9d0cb01cd76" align=right>

You can convert any thread into an EPUB (e-book format) or CBZ (comic, only images). The e-books have been tested in Calibre, Sumatra, and Kindle for different devices. In case you use Kindle, make sure not to export images as WebP. CBZ files can be opened by comic readers, like CDisplayEx, or renamed to .zip and used as an archive file.

To start, simply press the "EPUB" or "CBZ" button in the settings menu in the section "Export Thread to file".

<img src="https://github.com/user-attachments/assets/6a2006e4-c7d3-48eb-aa6a-c927b3a44c2b" align=right width=400>

## Metadata

Title and author will be automatically chosen from the first post, but you can freely change the text.  
Those values will reappear in the EPUB metadata, EPUB title page, and the output file name.

## Selecting Posts

The interface offers some filters to automatically select the posts for a nice reading experience.

* **Only Include Images** will drop all posts without an image.
* **Only Include Checked Posts** allows you to make a manual selection. More on that below.
* **Filter by Author** will only include posts from authors whose name or IDs are in the list. Use "Detect" to copy IDs/names from posts with images.
* **Exclude Author** will remove posts whose authors have a matching name or ID.

You can see which posts will be exported by pressing "Highlight".  
Afterward, you can also close the dialog, change the selection manually by using each post's checkmark, and use "Only Include Checked Posts" without additional filters for a manual selection.

## Image Format and Quality

The **image quality** section allows you to automatically convert all images.

* **Use Full Size Image** will use the original image as uploaded. This can be quite large, which will lead to longer processing times and larger file sizes.
* **Use Thumbnails** is the fastest option, but leads to tiny or blurry images. Best if you are mostly interested in the text.
* **Convert Image** will use HTML Canvas to convert image formats and dimensions. This will typically reduce file size and is faster than using full-size images, but does not support animations!

You can choose between three target formats: JPG, WebP, or No Conversion.

* **JPG**: If you use a Kindle device, JPG is the safest option. Reformatting typically also reduces file size. JPG does not support transparency or animations.
* **WebP**: The new image format and much better at compression. In principle, it supports animations; however, they don't survive the conversion process. Only the first frame will be preserved. Kindle does not support WebP.
* **Don't Convert**: This uses the original file format but still processes the images. The max. width/height values are applied, and animations will be lost.

The **Max Width** and **Max Height** options will preserve aspect ratio.

## Style (EPUB)

I prepared two layouts for the output of EPUB files.

* "Simple, Full Width Image": This layout will put images at the beginning of each post at full width and automatic height. Great for small devices, like smartphones, and for when you enjoy the images.
* "Simple, Floating Image with Max-Width": The same layout, but with a maximum width of 300px for the image and having it floating to the left side. This feels more similar to the website and is better for larger screens. Most readers support "full-viewing" the image with a context-action.
![](https://github.com/user-attachments/assets/c4c28ef4-0c0d-4641-a748-66494f6e1991)

## Adding Styles, Using Custom Styles

Since styles are hard-coded, you would have to open a feature request to add a new style officially.

To modify the code unofficially, you can search for the code

    <select id="BLICK_epub_styleSelect" class="BLICK_epub_select">
       <option>Simple, full-width images</option>
       <option>Simple, floating images with max. width</option>
    </select>

And add an option. The code uses normal CSS, which you can input in the "exportCBZ()" function at

    switch (this.filter.style) {
      default:
      case 0:
        zip.file("OEBPS/style.css", `
        div.post{margin-bottom: 25px;border-bottom: 1px dashed #ccc;padding: 10px;}
          img.thumb{width:90%;display: block;margin:auto;}
          span.post_title {color: red;font-weight: bold;}
          span.post_author {color: green;font-weight: bold;}
          div.postHead{display:flex;display: flex;justify-content: space-between;margin-bottom:15px;flex-wrap: wrap;}
          #hover-content {background-color: #f9f9f9;padding: 10px;border: 1px solid #ccc;box-shadow: 0px 0px 10px rgba(0,0,0,0.1);z-index: 1000;display: none;}
          span.unkfunc{color: #789922;}
        `);
        break;
        //...

Here you add a new "case 2:...break" construct

You can also open the files with an EPUB editor, like Calibre, or as an archive and search for the style.css file to edit it manually.

## Technical Background

The browser uses the JSZIP library from https://cdnjs.cloudflare.com/ajax/libs/jszip/3.6.0/jszip.min.js to generate CBZ and EPUB files.

The images are loaded using fetch requests and are stored within your cache and RAM. Most computers and browsers will have no problem exporting larger threads, but it might be necessary to select fewer posts or switch to the +100 pages. This also means that generating an EPUB/ZIP again with a different layout will be faster than the first time.

Aside from the HTML and style files, EPUB files contain a container file, container.xml, and a metadata file content.opf. Images are added in an "images/" subdirectory.

This process only happens in your browser. No data about you is collected or sent elsewhere while the EPUB/CBZ is generated.

The e-book creation does not transfer copyrights of posts and images to you, so I highly recommend non-commercial usage only.
