The Media Viewer opens up a piece/series of content over the current page for a closer/detailed look. The background is dimmed to give focus to the content being interacted with. It's great for slideshows and galleries, or anywhere you might not have a lot of room to see the piece of content in detail.

<br />

<table>
 <tbody align="left" valign="top">
  <tr>
   <th>Name</th>
   <td>MediaViewer</td>
  </tr>
  <tr>
   <th>Type</th>
   <td>Component</td>
  </tr>
  <tr>
   <th>Users</th>
   <td>
    IBM Customer <sup>(interacting with)</sup>
    <br />
    IBM Adopter <sup>(building with)</sup>
   </td>
  </tr>
  <tr>
   <th>Dependencies</th>
   <td>
    Expressive Modal <sup>[<a href="#f1">f1</a>]</sup>
    <br />
    Carousel <sup>[<a href="#f2">f2</a>]</sup>
   </td>
  </tr>
  <tr>
   <th>Status</th>
   <td>
    In progress ✍️ <br />
    <sub>(subject to change)<sub>
   </td>
  </tr>
 </tbody>
</table><br />

### Table of contents

 - [1 Expressive Modal](#1-expressive-modal)
 - [2 Viewer](#2-viewer)
     - [2.1 Viewer Media](#21-viewer-media)
     - [2.2 Viewer Title](#22-viewer-title)
     - [2.3 Viewer Description](#23-viewer-description)
 - [3 Carousel](#3-carousel)
 - [4 Thumbnails](#4-thumbnails)
     - [4.1 Thumbnail](#41-thumbnail)
 - [5 Progress Indicator](#5-progress-indicator)

<br />

![image](https://user-images.githubusercontent.com/3793636/68600933-f9116c80-0468-11ea-82e1-da928ef22f28.png)

##### Events

| event      | description                     |
|:---------- |:------------------------------- |
| `onOpen`     | Sets the Media Viewer's initial state. Start with the first piece of media unless otherwise specified. |
| `onClose`     | Reset state of Media Viewer. (e.g. stop playing videos) |

##### Props

|                       | data                   | type      | default        |
|:----------------------|:---------------------- |:--------- |:-------------- |
| <sup>(required)</sup> | `media`                | `Array`   |                |
| <sup>(required)</sup> | `media[#]`             | `Object`  |                |
| <sup>(required)</sup> | `media[#].src`         | `String`  |                |
| <sup>(required)</sup> | `media[#].alt`         | `String`  |                |
|                       | `media[#].title`       | `String`  |                |
|                       | `media[#].description` | `String`  |                |
|                       | `media[#].type`        | `String`  | "image"        |
|                       | `media[#].active`      | `Boolean` | `false`        |
|                       | `media[#].srcThumb`    | `String`  | `media[#].src` |


> ❓ Do we need options to override next/back labels? This could impact the Carousel <sup>[[f2](#f2)]</sup> work

> ❓ Do we want to open up events to be added to, or overridden?

##### React / Data example

```jsx
<MediaViewer
  media=[{
    type: 'image',
    active: true, // optional – defaults to false
    src: 'https://www...',
    srcThumb: 'https://www...', // optional – defaults to src if doesn't exist
    title: 'IBM LinuxONE III',
    description: 'Lorem ipsum dolor sit amet, consectetur adipiscing elit. Donec justo enim, placerat non ex ut, efficitur dapibus nisi.'
  },
  {...},
  {...},
  {...},
  {...},
  {...}]
/>
```

<br />

## 1 Expressive Modal

![image](https://user-images.githubusercontent.com/3793636/68598679-daa97200-0464-11ea-8501-d651b1cba5cc.png)

The Expressive Modal <sup>[[f1](#f1)]</sup> wraps the Media Viewer's content to be viewed, dims the background, and ultimately launches the experience based on a user's interaction.

> 👀 **See functional specs for Expressive Modal <sup>[[f1](#f1)]</sup>**

<br />

[Back to top](#table-of-contents)

<br />

## 2 Viewer

![image](https://user-images.githubusercontent.com/3793636/68616282-5b2e9980-048a-11ea-9e43-840b72e4e0ee.png)

The viewer contains all the details for a given media object being viewed. It presents a large piece of media to be viewed with supporting title and description to provide the user with more information about what they are looking at.

##### Logic

| key | condition             | description         |
|:--- |:--------------------- |:------------------- |
| 2   | `media.length === 1` | Stack media, title, and description <sup>[[2.1](21-viewer-media)][[2.2](22-viewer-title)][[2.3](23-viewer-description)]</sup>   |
| 2   | `media.length >= 1` | `@lg-breakpoint` Media <sup>[[2.1](21-viewer-media)]</sup> left, Title <sup>[[2.2](22-viewer-title)]</sup> and Description <sup>[[2.3](23-viewer-description)]</sup> right |

##### Example visual with 1 media object
<img src="https://user-images.githubusercontent.com/3793636/68614089-d17ccd00-0485-11ea-8096-58567c52a19f.png" width="50%" />

> 👀 **See logic for Carousel <sup>[[3](3-carousel)]</sup> returning `null`**

### 2.1 Viewer Media

##### Logic

| key | condition                                  | description         |
|:--- |:------------------------------------------ |:------------------- |
| 2.1 | `!media[#].title && !media[#].description` | Span full width     |
| 2.1 | `media[#].title \|\| media[#].description` | Span partial width  |

> 👀 **See design specs <sup>[[#f6](#f6)]</sup> for proper grid alignement**

##### Example visual at full width
<img src="https://user-images.githubusercontent.com/3793636/68613800-31bf3f00-0485-11ea-831f-3ce8e7db8fa9.png" width="50%" />

### 2.2 Viewer Title

##### Logic

| key | condition               | description         |
|:--- |:----------------------- |:------------------- |
| 2.2 | `!media[#].title`       | Renders `null`      |
| 2.2 | `media[#].title`        | Renders title       |

##### Example visual without title
<img src="https://user-images.githubusercontent.com/3793636/68613898-6501ce00-0485-11ea-8c7e-bfcf75bda40e.png" width="50%" />


### 2.3 Viewer Description

##### Logic

| key | condition               | description         |
|:--- |:----------------------- |:------------------- |
| 2.3 | `!media[#].description` | Renders `null`      |
| 2.3 | `media[#].description`  | Renders description |

##### Example visual without description
<img src="https://user-images.githubusercontent.com/3793636/68613966-882c7d80-0485-11ea-88d6-bbc010825e07.png" width="50%" />

> ❓ Are there different types of content? (e.g. table instead of paragraph, links, italics, bold?)

> ❓ Are there CTAs? (e.g. to maybe download a document like a PDF)

<br />

[Back to top](#table-of-contents)

<br />

## 3 Carousel

![image](https://user-images.githubusercontent.com/3793636/68598056-a6818180-0463-11ea-8562-7e1611b9c521.png)

The Carousel <sup>[[f2](#f2)]</sup> allows the Media Viewer to pass in slides of content for the user to loop through. In the Media Viewer's case, that content would be Thumbnails <sup>[[4.1](#41-thumbnail)]</sup>.

##### Logic

| key | condition         | description          |
|:--- |:----------------- |:-------------------- |
| 3 | `media.length === 1` | Carousel <sup>[[f2](#f2)]</sup> renders `null` |
| 3 | `media.length >= 2` | renders component    |

##### Example visual with 1 media object
<img src="https://user-images.githubusercontent.com/3793636/68614089-d17ccd00-0485-11ea-8096-58567c52a19f.png" width="50%" />

> 👀 **See logic for Viewer <sup>[[2](2-viewer)]</sup> layout change**

##### Events

| key | event        | description                 |
|:--- |:------------ |:--------------------------- |
| 3.1 | `onBack` | Updates Viewer <sup>[[2](#2-viewer)]</sup> to previous piece of content |
| 3.2 | `onNext`     | Updates Viewer <sup>[[2](#2-viewer)]</sup> to next content in line  |

##### React / Data example

```jsx
<Carousel
  onBack={previousViewer}
  slides={[
    <Thumbnail {...props1} />,
    <Thumbnail {...props2} />,
    <Thumbnail {...props3} />,
    <Thumbnail {...props4} />,
    <Thumbnail {...props5} />,
    <Thumbnail {...props6} />
  ]}
  onNext={nextViewer} 
/>
```

> ❓ Do we want to be able to pass in an active slide? So instead of starting at 1 every time there could be a scenario where we want to start on slide 6.

> 👀 **See functional specs for Carousel <sup>[[f2](#f2)]</sup>**

<br />

[Back to top](#table-of-contents)

<br />

## 4 Thumbnails
<img src="https://user-images.githubusercontent.com/3793636/68596618-23f7c280-0461-11ea-8b7f-b09a4b7b667a.png" width="800px" />

The Thumbnails <sup>[[4](#4-thumbnails)]</sup> passes in an array of Thumbnail <sup>[[4](#4-thumbnails)]</sup> components to the Carousel <sup>[[f2](#f2)]</sup>. Each button should have an event attached that will change the state of the Thumbnail <sup>[[4](#4-thumbnails)]</sup>, and the content within the Viewer <sup>[[2](#2-viewer)]</sup>. There must be two or more buttons present to render. Based on interactions with the Carousel <sup>[[f2](#f2)]</sup> the state of the Thumbnails <sup>[[4](#4-thumbnails)]</sup> will change.

> 👻 Legacy 4.1 Thumbnail List is hiding for now. Moved content to Carousel <sup>[[3](#3-carousel)]</sup> specs above.
<!-- #### 4.1 Thumbnail List
The Thumbnail List <sup>[[4.1](#41-thumbnail-list)]</sup> includes both Thumbnails <sup>[[4.2](#42-thumbnail)]</sup>, and Active Thumbnails <sup>[[4.3](#43-active-thumbnail)]</sup>

##### Logic
| key | condition         | description          |
|:--- |:----------------- |:-------------------- |
| 4.1 | `thumbnails <= 1` | Carousel <sup>[[f2](#f2)]</sup> renders `null` |
| 4.1 | `thumbnails >= 2` | renders component    |

> ❓Should the Thumbnails <sup>[[4](#4-thumbnails)]</sup> lazy load its content? Should this be considered for the Carousel <sup>[[f2](#f2)]</sup> work? -->

#### 4.1 Thumbnail

##### States
| key | visual | state    | description |
|:--------- |:--------- |:-------- |:----------- |
| 4.1 | <img src="https://user-images.githubusercontent.com/3793636/68481617-4e494600-01fd-11ea-9fd2-048b4f79a0fb.png" width="130px" /> | default    | This is the default state of the Thumbnail <sup>[[4.1](#41-thumbnail)]</sup> |
| 4.1 | | `:hover`   |  |
| 4.1 | | `:focus`   |  |
| 4.1 | | `:active`  |  |
| 4.1 | | `:visited` |  |

##### Events

| key | event      | description                 |
|:--- |:---------- |:--------------------------- |
| 4.1 | `onClick`  | Changes the Viewer <sup>[[2](#2-viewer)]</sup> content<br /> |

> 👻 Legacy 4.2 `onClick` Changes Thumbnail <sup>[[4.2](#42-thumbnail)]</sup> to an Active Thumbnail <sup>[[4.3](#43-active-thumbnail)]</sup> is moving to Carousel <sup>[[f2](#f2)]</sup> work.

##### React / Data Example

```jsx
<Thumbnail
  src={media[#].srcThumb}
  alt={media[#].alt}
  onClick={changeViewer}
/>
```

> 👻 4.3 Active Thumbnail is hiding for now. Moving to Carousel <sup>[[f2](#f2)]</sup> work.
<!-- #### 4.3 Active Thumbnail
>
>> 🚨 The Active Thumbnail <sup>[[4.3](#43-active-thumbnail)]</sup> is mostly, if not all of it should be included within the Carousel <sup>[[f2](#f2)]</sup> work. We shouldn't even need to pass in any type of events (e.g. `onClick`)
>
>A Thumbnail <sup>[[4.2](#42-thumbnail)]</sup> becomes an Active Thumbnail <sup>[[4.3](#43-active-thumbnail)]</sup> when it is clicked on, or when the Carousel <sup>[[f2](#f2)]</sup> progresses to the next item.
>
>##### States
>| key | visual | state    | description |
>|:--------- |:--------- |:-------- |:----------- |
>| 4.3 | <img src="https://user-images.githubusercontent.com/3793636/68481584-3a054900-01fd-11ea-8198-031ba2b38e6b.png" width="130px" /> | default     | The Active Thumbnail <sup>[[4.3](#43-active-thumbnail)]</sup> indicates its content is being viewed. |
>| 4.3 | | `:hover`   |  |
>| 4.3 | | `:focus`   |  |
>| 4.3 | | `:active`  |  |
>| 4.3 | | `:visited` |  |
>
>##### Events
>| key | event      | description                 |
>|:--- |:---------- |:--------------------------- |
>| 4.3 | `onClick`  | None                        | -->

#### Aspect ratio
The Thumbnail's <sup>[[4.1](#41-thumbnail)]</sup> aspect ratio is set by the image provided. It has a `height: 100%` of the Carousel's <sup>[[f2](#f2)]</sup> container height, and the aspect ratio of the image sizes it down/up appropriately.

##### Visual example
<img src="https://user-images.githubusercontent.com/3793636/68483697-a5511a00-0201-11ea-82e0-723b4c400c31.png" width="400px" />

<br />
<br />

[Back to top](#table-of-contents)

<br />

## 5 Progress Indicator

![image](https://user-images.githubusercontent.com/3793636/68598296-20b20600-0464-11ea-92db-4a244c6846c3.png)

> ❓ Will the progress indicator be apart of the Carousel component, or part of the Media Viewer?

<br />

[Back to top](#table-of-contents)

<br />

***

<sup><a name="f1">f1</a>: <a href="https://github.com/photodow/ibm-dotcom-library/wiki/%5Bfs%5D-Expressive-Modal">[fs] Expressive Modal</a></sup>
<br />
<sup><a name="f2">f2</a>: <a href="https://github.com/photodow/ibm-dotcom-library/wiki/%5Bfs%5D-Carousel">[fs] Carousel</a></sup>
<br />
<sup><a name="f3">f3</a>: <a href="#">Wireframes (Coming soon)</a></sup>
<br />
<sup><a name="f4">f4</a>: <a href="https://codepen.io/photodow/full/jOOxQgd">Carousel prototype</a></sup>
<br />
<sup><a name="f5">f5</a>: <a href="#">Designs (Coming soon)</a></sup>
<br />
<sup><a name="f6">f6</a>: <a href="#">Design specs (Coming soon)</a></sup>
<br />