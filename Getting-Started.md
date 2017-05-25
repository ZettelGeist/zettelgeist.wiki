ZettelGeist is only a few days old at the time of writing and is thus a work in progress. We're certainly excited about the direction in which the work is heading but at the same time don't want to commit to the interfaces you see here. At least until release (expected mid-summer) you should assume that many aspects of the interface and internals might change.

Owing to the nature of our work, where we are often keeping some proprietary materials in actual Zettels (that is, our notes), we cannot provide actual data files for you at this time. You most certainly can write your own notes based on literature you might be reviewing for your own scholarly project but we cannot provide any of our data sets (yet).

Luckily, we have a script that can *generate* some test data for you. The instructions here assume you have done a checkout or download of the ZettelGeist system and installed any needed dependencies. That is covered on our Installation page (or will be soon).

Let's start by creating some data so we can take the tool for a spin. We'll generate enough data so the random words we are using in our searches will work! Keep in mind that the answers you get to queries might vary from what you see here.

```shell
$ python generate_random_zettels.py 1000
Generating 1000 docs. Please wait.
...100
...200
...300
...400
...500
...600
...700
...800
...900
...1000
```

This will create a folder, `data`, in the same directory. (The random generation tool is not quite as configurable as our other tools--yet. So there are no options to change the location where this is written.)

To make sure you got some actual data:

```shell
$ ls -l data | wc -l
1001
```
You're more than welcome to look at what gets generated in this folder. We are generating random filenames with random contents in ZettelGeist format.

As an example, here is one of the randomly generated notes that appears in my folder:

```yaml
$ more overtime-invoice-cents-aggravation-gun-stamp-fractures-exhausts.yaml 
bibkey: opinion preservers tick lights partners basis pit diamonds plow
bibtex: convulsions radar return feeders ticket circuitry
cite: circuits semaphore clearances straw additions
dates: television possessions colleges catalogs overflow news major taps
inline: conjunction harness blurs bands signature purposes sash minutes plug
mentions: [Zac, Annabella, Cooper, Noreen, Roy, Mada, Hector, Jodi, Owen, Brandi]
note: tars chimney tear interval sailors
outline: root tanks majority vendors ornament zip stall
ris: operation bites microphones latitudes laboratory typewriter son fiction languages
summary: deaths sunday receiver formulas beginners police blindfolds deposits dots
  tub canvas sir sum multitask buzzer retrieval blur surface reinforcement threat
  advantage speeds stars overalls danger display sentence swells prerequisite scrap
  alphabets centimeters dots tray doorstep losses park ditches frigates turnarounds
  emitters binder handlers lighters poison curve fruits nozzle inlet runway counts
  training discards cashier azimuths cure restraints twist drunkeness combs ammonia
  apples rock tourniquet lookout discrepancy symptoms schoolrooms crack significance
  formations probabilities sharpeners drivers twos knives breasts plan agreements
  conjunctions loran depositions thyristors tones income personalities hatches alternate
  drawings disks wash recipient congress regulators auditor arch leak tapers levers
  breaks pennant hardcopies hardcopies executions ringing structures
tags: [top, puddle, vessels]
text: precision sleeves qualifiers hoists schoolrooms knot rig friend daybreak forests
  approval drivers nozzles boost marines shape interface farad date house puffs breasts
  badges blows science specialization talk control employee test chances silk guns
  patients confusions sleeve cargoes rifle overload pilot donor elections knees solution
  glides preventions sons superstructures lumps list establishment filler detachment
  pavement trials slot refunds dynamometer lifeboats superlatives reason securities
  injection listings thresholds resistances input eliminator body governments rescuer
  erasers cruiser acronym qualifiers sod thimbles diagnosis disgust soils convulsions
  altimeter airplane similarity strokes digestion desires future snow shaves vines
  web microphone foam tuesdays company launchers pennant coder convention console
  limbs springs cylinders records litres ball construction perforators
title: ring waterlines muscles priority turbine communities
url: planes blindfold topping secretary centerline seams discrimination
```
