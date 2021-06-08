(By @pdehaan in https://github.com/mozilla-extensions/bergamot-browser-extension/issues/213#issue-910784239)

Not sure if this is helpful to anybody at all, but it was somewhat interesting to have the /ca/ and /es/ versions of the https://www.apple.com/ipad-pro/ page open side by side and scroll through them and try comparing the translations on a long page with lots of technical-adjacent terminology.

I never expected the translations to match 100%, but they are very good and I'm able to understand about 98% of the ES=>EN translations. 

Perhaps most interesting was:

| LANGUAGE | STRING | 
|---|---|
| EN | 12.9” Liquid Retina XDR display. Best and brightest.
| ES | 12,9″ Pantalla Liquid Retina XDR. Brillante en todos los sentidos.
| ES=>EN | 12.9th Liquid Retina XDR screen. Brilliant in every way.

For some reason, the `12,9"` gets translated into `12.9th` (maybe something doesn't parse/understand inches). 🤷 

Or this:

| LANGUAGE | STRING |
|---|---|
| EN | Cameras. You’ll want to turn your video on for this.
| ES | Cámaras. Ojos, para qué os quiero.
| ES=>EN | Cameras. Eyes, what do I love you for?
| ES=>EN (Google Translate) | Cameras. Eyes, what do I want you for?

As far as I can tell, the translation is... good? I verified w/ Google Translate and they came back with a similar result.

Another:

| LANGUAGE | STRING |
|---|---|
| EN | The ultimate iPad experience. Now with breakthrough M1 performance, a breathtaking XDR display and blazing‑fast 5G wireless. Buckle up.
| ES | La experiencia iPad definitiva. Ahora con el rendimiento increíble del chip M1, una pantalla XDR espectacular y conexión 5G ultrarrápida. Abróchate el cinturón.
| ES=>EN | The final iPad experience. Now with the incredible performance of the M1 chip, a spectacular XDR display and ultra-fast 5G connection. **Absuck your belt.**
| ES=>EN (Google Translate) | The ultimate iPad experience. Now with the incredible performance of the M1 chip, a spectacular XDR display and lightning-fast 5G connection. **Fasten your seatbelt.**

---

## RESULTS

| https://www.apple.com/ca/ipad-pro/ | https://www.apple.com/es/ipad-pro/ (translated) |
|----|----|
| Overview, Why iPad, Tech Specs, Buy | Description, Why iPad, Specifications, Buy |
| iPad Pro - Supercharged by the Apple M1 Chip. | iPad Pro - Superpowered with Apple's M1 chip. |
| Mind-blowing performance. | A crazy performance.
| XDR. Liquid Retina to the extreme.  | XDR. Liquid Retina pushed to the limit.
| 5G - Superfast cellular speeds. | 5G - Mobile data at vertigo speeds.
| M1 XDR 5G OMG. | M1 XDR 5G OZ..
| The ultimate iPad experience. Now with breakthrough M1 performance, a breathtaking XDR display and blazing‑fast 5G wireless. Buckle up. | The final iPad experience. Now with the incredible performance of the M1 chip, a spectacular XDR display and ultra-fast 5G connection. Absuck your belt.
| iPad Pro and M1. Power couple. | iPad Pro and chip M1. More and more. 
| M1 chip. With M1, iPad Pro is the fastest device of its kind. It’s designed to take full advantage of next‑level performance and custom technologies like the advanced image signal processor and unified memory architecture of M1. And with the incredible power efficiency of M1, iPad Pro is still thin and light with all‑day battery life, making it as portable as it is powerful.1 |  Chip M1. The M1 makes the iPad Pro the fastest device in its category. Do with the iPad whatever you want thanks to the enormous power of the M1 chip and its custom technologies, such as the advanced image signal processor and unified memory architecture. It is so efficient that it gives you power and autonomy for the whole day without giving1 up the compact and lightweight design of the iPad Pro. 
| Faster performance and graphics. The 8‑core CPU of M1 delivers up to 50 percent faster performance. And M1 has an 8‑core GPU in a class of its own, providing up to 40 percent faster graphics performance to iPad Pro. So you can build intricate AR models, play games with console‑quality graphics at high frame rates and more. |  Faster graphics and performance. With its eight-core CPU, the M1 chip gives you up to 50 % more performance. It also has an impressive eight-core GPU that accelerates the graphic performance of the iPad Pro by up to 40 percent. It will come from luxurious to create complex augmented reality models, playing with console-level graphics at a frequency of huge frames and a thousand more. 
| 12.9” Liquid Retina XDR display. Best and brightest. Extreme dynamic range comes to the 12.9-inch iPad Pro.2 The Liquid Retina XDR display delivers true-to-life detail with a 1,000,000:1 contrast ratio, great for viewing and editing HDR photos and videos or enjoying your favourite movies and TV shows. It also features a breathtaking 1000 nits of full‑screen brightness and 1600 nits of peak brightness. And advanced display technologies like P3 wide colour, True Tone and ProMotion. | 12.9th Liquid Retina XDR screen. Brilliant in every way. The extreme dynamic range reaches the 12.9-inch iPad Pro.2 The Liquid Retina XDR display shows you images with an impresponent level of detail and a contrast of 1,000,000:1. You'll notice when watching and editing HDR photos and videos or when you put your favorite movies and series on. There's nowhere else: it also has a full-screen brightness of 1,000 nits and a brightness peak of 1,600 nits, wide chromatic range (P3) and advanced technologies such as True Tone or ProMotion.
| Mini‑LEDs. To achieve extremely high brightness, we used an array of LEDs across the entire back of the display. To fit them in the incredibly thin iPad Pro, we used custom‑designed mini‑LEDs that are 120 times smaller than the previous generation. And custom optical films and diffusers mix the light more efficiently so it can fit in a design that’s just 6.4mm thin. | Mini-LED. To achieve an exceptional brightness, we have integrated into the back of the screen a set of special mini-LEDs that occupy 120 times less than those of the previous generation. In addition, we have incorporated optical films and diffusers that mix light more efficiently. All this without altering the ultra-thin design of the iPad Pro, only 0.64 cm thick. 
| Local dimming zones. Over 10,000 mini‑LEDs are grouped into more than 2500 local dimming zones. Depending on the content, the brightness in each zone can be precisely adjusted to achieve an astonishing 1,000,000:1 contrast ratio. Even the most detailed HDR content with the finest specular highlights — like galaxies and action movie explosions — are more true to life than ever. | Local attenuation zones. The more than 10,000 mini-LEDs are grouped into more than 2,500 local attenuation areas. Depending on the content, the brightness of each of these areas can be regulated to reach a brutal contrast of 1,000,000:1. Even the most detailed HDR images and with the most spectacular light effects, such as galaxies and explosions in action movies, are more realistic than ever. 
| 11” Liquid Retina display. Pixel‑perfect portability. | 11th Liquid Retina screen. Portability. With all his pixels.
| Easy on the eyes. Easy to carry. The Liquid Retina display on the 11‑inch iPad Pro is not only gorgeous and portable, it also features incredibly advanced technologies.2 Like ProMotion, True Tone, P3 wide colour and ultralow reflectivity, which make everything feel responsive and look stunning. | Easy to wear. Easy to worship. The 11-inch iPad Pro's Liquid Retina display has an extraordinary and ultra-portable design, but it is also packed with advanced technologies2 such as ProMotion or True Tone. If you add to that the broad P3 chromatic range and extremely low reflectivity, the result is an impressionable image and a response to your immediate gestures. 
| 5G and Wi‑Fi. Fast friends. | 5G and wifi. Flying I'm going.
| Blazing‑fast connection. iPad has always been uniquely portable with superfast Wi‑Fi and cellular options. Now with 5G capabilities, you can connect to the fastest wireless networks when you need to download files, stream movies, collaborate with colleagues and upload content on the go. And iPad Pro has the most 5G bands of any device of its kind — so it can get 5G in more places.3 | A connection called speed. The iPad has always been synonymous with portability thanks to a supersonic wifi connection and mobile data option. Now it's also compatible with the 5G, so you connect to the fastest wireless networks when you want to upload or download files, watch series or work as a team you're where you are. As if that weren't enough, the iPad Pro is the device in its category that supports the most 5G bands, so you can enjoy this3 technology in more places.
| Learn more about cellular for iPad | Learn more about the mobile connection for the iPad
| Wi‑Fi 6. Fast wireless connections are critical to getting things done. With Wi‑Fi 6, rest assured that you’ve got the fastest Wi‑Fi available. | Sixth generation Wi-Fi. So your productivity doesn't decline, you need an ultra-fast wireless connection. That's why the iPad Pro carries sixth-generation wifi technology, which gives you the maximum speed possible when connecting to wireless networks.
| Cameras. You’ll want to turn your video on for this. | Cameras. Eyes, what do I love you for?
| Ultra Wide camera with Center Stage. iPad Pro features a new Ultra Wide camera with a 12MP sensor and a 122‑degree field of view, making it perfect for FaceTime and the new Center Stage feature. It’s also great for epic Portrait mode selfies. And it works with the TrueDepth camera to securely unlock iPad Pro with Face ID. | Ultra wide angle with Central frame. The iPad Pro premieres an ultra wide-angle with 12 Mpx sensor and 122-degree field of view, perfect for speaking for FaceTime, using the new Central Framing feature and making memorable selfies in Portrait mode. In addition, it works with the TrueDepth camera to unlock the iPad Pro safely with Face ID. 
| Center Stage. The all‑new Center Stage uses the Ultra Wide camera and machine learning to change the way you participate in video calls. As you move around, it automatically pans to keep you centred in the frame. When others join in or leave the call, the view expands or zooms in. Center Stage works with FaceTime and other video conferencing apps for an even more engaging experience. | Frame Central. The new Central Frame feature takes advantage of the ultra wide angle and machine learning to place you in the center of the image during the video calls. If you move, adjust the frame automatically so you don't lose sight, and keep you away or zoom in as needed when other people join or get out of the call. This feature works with FaceTime and other video call apps. Sleeping anything to steal your prominence. 
| Pro cameras. Wide and Ultra Wide cameras help you capture the perfect photo or video, or even set up a multicamera filmmaking rig. And with the more powerful ISP in the M1 chip, iPad Pro now features Smart HDR 3. | Pro cameras. With the wide angle and the ultra wide angle you can take amazing photos and videos, and even create a multi-camera system to film your own short. And thanks to the M1 chip super-powerful image signal processor, the iPad Pro puts HDR Smart 3 technology at your fingertips.
| LiDAR. The LiDAR Scanner measures how long it takes light to reflect back from objects, so it can create a depth map of any space you’re in and unlock immersive AR experiences. And it works with the powerful ISP to more accurately focus images and videos in low‑light conditions and reduce capture time. | LiDAR. The LiDAR scanner measures how long it takes to reflect from objects and creates a map of depth of the space you are in, so you can fully immerse yourself in augmented reality. In addition, it teams with the powerful image signal processor to reduce capture time and focus images and videos more accurately even if there is little light.
| Thunderbolt. A port that’s ready to rumble. | Thunderbolt. The port's going.
| For powerful creative workflows. Now with Thunderbolt, this is the fastest, most versatile port ever on iPad. It works with existing USB‑C connectors and opens up an extensive ecosystem of high‑performance accessories for iPad Pro — like fast external storage, displays and docks. Transfer huge assets or even drive the Pro Display XDR at full 6K resolution. | Creativity calls for creativity. The Thunderbolt Harbour is the fastest and most versatile one has ever had an iPad. It offers compatibility with USB-C connectors and gives you access to an entire ecosystem of high-performance accessories for the iPad Pro, such as external hard drives, monitors and Dock bases. You can transfer huge files or even use the Pro Display XDR to a real 6K resolution.
| Magic Keyboard. Apple Pencil. Endless possibilities. | Magic Keyboard. Apple Pencil. Infinite possibilities.
| Pro accessories. Apple Pencil, Magic Keyboard and the Smart Keyboard Folio open up even more ways to use iPad Pro. Draw a masterpiece, take notes or knock out a business plan. These versatile accessories are designed to take your work and creativity to the next level.4 | Pro accessories. The Apple Pencil, the Magic Keyboard and the Smart Keyboard Folio multiply the potential of the iPad Pro. Draw a masterpiece, take notes or design a business plan. These versatile accessories are designed for your work and4 creativity to reach stellar levels. 
| Apple Pencil. With the power of Apple Pencil, iPad Pro transforms into an immersive drawing canvas and the world’s best note‑taking device. It sets the standard for how drawing, marking up documents and even filling in text fields should feel — intuitive, precise and magical. | Apple Pencil. The Apple Pencil turns your iPad Pro into a blank canvas and also a supersophisticated notebook. Draw, do annotations in documents and fill in text fields. With the Apple Pencil, every gesture is intuitive and precise, almost magical.
| Magic Keyboard. Magic Keyboard features a responsive typing experience and a built‑in trackpad that gives you new ways to work with iPadOS. So you can write your novel, crank out a term paper or rip through your inbox. And with backlit keys, you can get things done in any light. | Magic Keyboard. The Magic Keyboard keyboard helps you write comfortably and carries an integrated trackpad that further expands the possibilities of iPadOS. Dare with a novel, the master's end project or the end-of-use emails from your inbox. And with the backlit keys, the lack of light will no longer be an excuse.
| iPadOS. Smooth operating system. | - iPadOS. Professional. Very professional.
| Easy to use. Uniquely iPad. iPadOS builds on the same powerful foundation as iOS, while offering distinct experiences designed for the capabilities of iPad. Multitask effortlessly with touch or navigate the system with a trackpad. And with iPadOS 14, you can do even more, like copy and paste handwritten notes as text and write in any text field with Scribble. | As easy to use as just the iPad. iPadOS uses iOS engineering as its base and incorporates features designed to enhance all the possibilities offered by the iPad. Use Multi-Touch gestures for multitasking or navigate the interface comfortably with a trackpad. With iPadOS 14 you can do even more, such as copying and pasting handwritten notes or filling out any text field with the Write to Hand feature.




