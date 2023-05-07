# Nai command

## Initial name was given because of the novelAI thing but now it contains many more models

### Syntax

`/nai prompt:(p) checkpoint:() negative_prompt:() mode:() sampler:() steps:() nsfw:() alter:() private:() lora:() image:() info:()`

Now that i take a look it looks kinda complicated, but anyway Σ(･ω･ﾉ)ﾉ！

**Simple Usage Example**

`/nai prompt:cute girl checkpoint:AbyssOrange Mix 3`

_That is all one actually needs to get it to work, the prompt and the checkpoint_

anyhow, lets learn what each thingie does, first the prompt
## Prompt

The Prompt is whatever you want the AI to draw for you, you can try giving it either keywords or tags like `blood, night, forest`
or you can try giving it an instructional prompt like `john wick driving a car in a snowy road`
either those would have the checkpoint try to generate something out of it, as long as it is a string and a recognizable thing, it should work regardless.

Now there are some things one should probably take note of (this might or might not work depending on the checkpoint)

there is something called "strength" for the generation, which will increase or decrease for the word surrounded by the following:

* {{{ }}} around keywords to increase their strength.
* [[[ ]]] or ((())) to decrease their strength.

or (depending on the model)

* [[[ ]]] to decrease their strength.
* ((( ))) to increase their strength.

the more surrounded it is the more it increases/decreases.
adding commas between keywords is good practice.
for more information you might wanna search up "prompt engineering" on your browser.

## Checkpoint

The checkpoint is the important thing, it is actually the model which will run your generation, a checkpoint is a model which was trained on a specific dataset of images and will most likely do a better job at some things than at others, here are some examples of checkpoints

### Abyss Orange Mix X

The abyss orange models are very nice at drawing anime styled images and are biased towards it, so if you want to try generating something Anime-like, then this is your model (except most models are biased towards anime but anyway).

### Realistic Vision

Here is a model that is not biased towards anime but rather towards reality, it will attempt to generate most of its prompts, if not all, in a real like style, it is pretty good if you want realistic things, just like a real life picture.

### Holokuki

Holokuki is not only biased towards anime, but also biased towards VTubers, if you want to draw a specific vtuber, this model is most likely to give you what you want.

### Fantastel

I'm actually not really sure if this one is biased towards anime or not, but from what I remember it should be very good at drawing landscapes, backgrounds and scenarios, so if you want something like that, give it a try.

### Anything V4.5

the Anything model, as the name implies should be able to draw... well Anything ! hehehe, I'm not entirely sure, but it shouldn't be biased towards anything(?) or maybe it is biased towards anime too, anyhow it should be able to draw anything if one tries, most likely.

### Dreamlike Photoreal

The Dreamlike, this one is biased towards real things, but also photorealistic, so it might look surreal rather than a real thing, depending on what you want, but it is also a good model for real life things, so give it a try too, hehehe (≧▽≦)

### Kenshi

Kenshi is a model biased towards anime, however, it is very good at drawing pixelart of things, so if you for some reason want a pixelart, Kenshi is the model for you, just give your prompt the pixelart tag and it should all work out somehow （＾ｖ＾）.

_Other models are all most likely biased towards anime too but just different (will give different generations since they are different models) so I won't list them here (at least not right now), because there are many and I'm lazy._

## Negative Prompt

The Negative prompt, something very useful, It is just like the prompt, except, whatever you input here, will less likely to appear on your drawing, or not even appear at all, consider it like a blacklist of things you don't want on your drawing. it works just like a regular prompt, as long as it is a string, it should work, the increase and decreasing of strength should also work.

## Mode

Mode, the mode is for one to set the resolution of the image that will be generated, the default mode is portrait mode, I'll now list the modes available.

Landscape: Landscape mode (768x1024) has a resolution of 768 pixels of height and 1024 pixels of width.
Portrait (Default): Portrait mode (1024x768) has a resolution of 1024 pixels of height and 768 pixels of width.
Album Cover: Album Cover mode (512x512) has a resolution of 512 pixel of height and width.

## Sampler

Now this is a kind of advanced thing, if you don't know what it means you should probably leave it alone, but if you don't wanna then just give this a quick read.

Think of the sampler as the one painting the images, so each sampler will give different results, some models look better with different samples, but they should all default to their most compatible sample if you leave this option alone regardless, change at your own risk.

## Steps

think of Steps like the amount of times or cycles the image tries to be generated till it actually becomes a image, the more steps, the longer it takes to generate, max steps is 100, default steps is 28, you don't really need to bother with this option unless you know what you're doing or want to mess with it.

## NSFW

this option will either allow or disallow nsfw in the generation, alas it will only attempt to, there is no guarantee whatsover that one will not get a nsfw result if one input naughty words or something akin to that in the prompt, consider this but a safelock, beware.

## Alter (Deprecated, will be removed later)

[REDACTED]

## Private

This option will have the image generated either only for you or for everyone to see, depending on the selected option, one shouldn't have trouble with it. 
this option defaults to private if not set.

## LoRA

LoRA are like mini models which are trained on specific things, this option would, if one input the file name of the lora correctly, use said lora to influence with the generation and have it generate based on itself. if you don't know what the available LoRAs are you should leave this option alone.

## Image

this is the initial image for the generation to be based on, it will attempt to generate from said image, if something goes wrong, one probably used a corrupted file or a unsupported format, if one is experiencing issues, attempt to use a screenshot of said file.

## Info

This option will either show or hide the debug information of the generation, depending on the selected value
if not set, this option defaults to Hide.
