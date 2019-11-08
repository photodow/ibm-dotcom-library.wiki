The media viewer opens up a piece/series of content over the current page for a closer/detailed look. The background is dimmed to give focus to the content being interacted with. It's great for slideshows and galleries, or anywhere you might not have a lot of room to see the piece of content.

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
 - [2 Exhibit](#2-exhibit)
     - [2.2 Exhibit item](#22-exhibit-item)
     - [2.2 Exhibit details](#22-exhibit-details)
 - [3 Carousel](#3-carousel)
 - [4 Thumbnails](#4-thumbnails)
     - [4.1 Thumbnail list](#41-thumbnail-list)
     - [4.2 Thumbnail](#42-thumbnail)
     - [4.3 Active thumbnail](#43-active-thumbnail)

<br />

![image](https://user-images.githubusercontent.com/3793636/68478996-df68ee80-01f6-11ea-80b0-70b488a22fce.png)

<br />

## 1 Expressive Modal

![image](https://user-images.githubusercontent.com/3793636/68403497-a3745180-0142-11ea-9313-dd7cd2cf165a.png)

The Expressive Modal <sup>[[f1](#f1)]</sup> wraps media viewer's content to be viewed, dims the background, and ultimately launches the experience based on a user's interaction.

> 👀**See functional specs for Expressive Modal <sup>[[f1](#f1)]</sup>**

<br />

[Back to top](#table-of-contents)

<br />

## 2 Exhibit

![image](https://user-images.githubusercontent.com/3793636/68414138-36b68280-0155-11ea-94be-85de8b3e5166.png)

asdf

### 2.1 Exhibit item

asdf


### 2.2 Exhibit details

| Name  |

> ❓Are there different types of content? (e.g. table instead of paragraph, links, italics, bold?)

> ❓Are there CTAs? (e.g. to maybe download a document like a PDF)

<br />

[Back to top](#table-of-contents)

<br />

## 3 Carousel

![image](https://user-images.githubusercontent.com/3793636/68413910-cf98ce00-0154-11ea-9994-17a587c077da.png)

The Carousel <sup>[[f2](#f2)]</sup> allows the media viewer to pass in sections of content for the user to loop through. The media viewer will display (6 at most) sections with a button and an `onClick` event attached. See the prototype <sup>[[f4](f4)]</sup> built to demonstrate how this should function.

> 👀 **See functional specs for Carousel <sup>[[f2](#f2)]</sup>**

> ❓Will the progress indicator be apart of the Carousel component, or part of the media viewer?

<br />

[Back to top](#table-of-contents)

<br />

## 4 Thumbnails
<img src="https://user-images.githubusercontent.com/3793636/68502495-1e626880-0226-11ea-829a-61328ec19e6e.png" width="700px" />

The Thumbnails <sup>[[4](#4-thumbnails)]</sup> passes in an array of buttons to the Carousel <sup>[[f2](#f2)]</sup> component. Based on interactions with the Carousel <sup>[[f2](#f2)]</sup> the state of the Thumbnails <sup>[[4](#4-thumbnails)]</sup> will change. Each button should have an event attached that will change the state of the thumbnail, and the content within the exhibition. There must be two or more buttons to present to render.

It will display (6 at most) sections with a button that has an `onClick` event attached. See the prototype <sup>[[f4](f4)]</sup> built to demonstrate how this should function.


#### 4.1 Thumbnail List
The Thumbnail List <sup>[[4.1](#41-thumbnail-list)]</sup> includes both Thumbnails <sup>[[4.2](#42-thumbnail)]</sup>, and Active Thumbnails <sup>[[4.3](#43-active-thumbnail)]</sup>

##### Logic
| key | condition         | description         |
|:--- |:----------------- |:------------------- |
| 4.1 | `thumbnails <= 1` | Carousel <sup>[[f2](#f2)]</sup> renders `null` |
| 4.1 | `thumbnails >= 2` | renders component   |
| 4.1 | `thumbnails <= 6` | in view at all time |
| 4.1 | `thumbnails <= 6` | in view at all time |

> ❓Should some of this logic be baked into the Carousel <sup>[[f2](#f2)]</sup> work?

#### 4.2 Thumbnail
##### States
| key | visual | state    | description |
|:--------- |:--------- |:-------- |:----------- |
| 4.2 | <img src="https://user-images.githubusercontent.com/3793636/68481617-4e494600-01fd-11ea-9fd2-048b4f79a0fb.png" width="130px" /> | default    | This is the default state of the thumbnail <sup>[[4.2](#42-thumbnail)]</sup> |
| 4.2 | | `:hover`   |  |
| 4.2 | | `:focus`   |  |
| 4.2 | | `:active`  |  |
| 4.2 | | `:visited` |  |

##### Events

| key | event      | description                 |
|:--- |:---------- |:--------------------------- |
| 4.2 | `onClick`  | Changes the exhibit <sup>[[2](#2-exhibit)]</sup> content `AND` changes thumbnail <sup>[[4.2](#42-thumbnail)]</sup> an active thumbnail <sup>[[4.3](#43-active-thumbnail)]</sup> |

#### 4.3 Active Thumbnail

> 🚨The active thumbnail <sup>[[4.3](#43-active-thumbnail)]</sup> is mostly if not all of part of the Carousel <sup>[[f2](#f2)]</sup> work. We shouldn't even need to pass in any type of events (e.g. `onClick`)

A thumbnail <sup>[[4.2](#42-thumbnail)]</sup> becomes an active thumbnail <sup>[[4.3](#43-active-thumbnail)]</sup> when it is clicked on, or when the Carousel <sup>[[f2](#f2)]</sup> progresses to the next item.

##### States
| key | visual | state    | description |
|:--------- |:--------- |:-------- |:----------- |
| 4.3 | <img src="https://user-images.githubusercontent.com/3793636/68481584-3a054900-01fd-11ea-8198-031ba2b38e6b.png" width="130px" /> | default     | The active thumbnail <sup>[[4.3](#43-active-thumbnail)]</sup> indicates its content is being viewed. |
| 4.3 | | `:hover`   |  |
| 4.3 | | `:focus`   |  |
| 4.3 | | `:active`  |  |
| 4.3 | | `:visited` |  |

##### Events
| key | event      | description                 |
|:--- |:---------- |:--------------------------- |
| 4.3 | `onClick`  | None                        |



#### Events
| key | name       | event      | description                 |
|:--- |:---------- |:---------- |:--------------------------- |
| 1   | thumbnail  | `onClick`  | Changes the exhibit content |
| 2   | active thumbnail  | `onClick`  | Nothing happens      |
| 1   | thumbnail  | `onLoad`   |  |

> ❓Should the Thumbnails <sup>[[4](#4-thumbnails)]</sup> lazy load its content? Should this be considered for the Carousel <sup>[[f2](#f2)]</sup> work?

#### Count conditions
| key  | name .         | state    | description |
|:---- |:-------------- |:-------- |:----------- |
| 3 | thumbnail list | description                 |

#### Aspect ratio
The thumbnail's aspect ratio is set by the image provided. It has a `height: 100%` of the Carousel's <sup>[[f2](#f2)]</sup> container height, and the aspect ratio of the image sizes it down/up appropriately.

##### Visual example
<img src="https://user-images.githubusercontent.com/3793636/68483697-a5511a00-0201-11ea-82e0-723b4c400c31.png" width="400px" />

<br />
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