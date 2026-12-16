---
layout: project
title: "Dynamics of modified wheelchair pushed from the side"
date: 2024-09-12
summary: This patented wheelchair modification allows the caregiver to push the wheelchair while walking beside the occupant without additional effort.
tags: [rehabilitation, vehicle dynamics]
status: "Published"
collaborators:
   - "Matto Leeuwis"
   - "Job Sesink"
   - "Lucy Bennett"
   - "Emma Schippers"
   - "Marieke Vassen"
   - "Bram Sterke"
   - "Katie Poggensee"
   - "Heike Vallery"
image: /assets/projects/ziggy-thumb.jpg   # path to the thumbnail
image_alt: Caregiver walking beside a wheelchair user while pushing the wheelchair from the side, as published in Leeuwis et al. (2024, PLOS ONE).                # optional
\# code: https://github.com/USER/REPO            # (add if/when public)
link: https://doi.org/10.1371/journal.pone.0307759
---
Traditional wheelchairs are pushed from behind the occupant, which means the caregiver and occupant cannot see each other. This position makes it hard to communicate, and is less social than walking next to each other. Pushing a wheelchair while walking next to the occupant would solve this. However, pushing from next to the wheelchair would make the wheelchair turn, requiring a constant effort from the caregiver to maintain a straight trajectory.

In this work, we explore a simple modification to the front castor wheel of the wheelchair that allows pushing it from the side without additional effort. By introducing a small slant angle, the castor wheel provides a force that counteracts the rotation caused by pushing the wheelchair from the side, allowing the caregiver to push the wheelchair from the lateral position without exerting effort to maintain a straight trajectory. 

<figure>
  <video controls preload="metadata" playsinline
         src="{{ '/assets/projects/ziggy-S3-video.mp4' | relative_url }}"
         type="video/mp4" style="max-width:100%; height:auto;">
    Your browser can’t play this video.
    <a href="{{ '/assets/projects/ziggy-S3-video.mp4' | relative_url }}">Download MP4</a>.
  </video>
  <figcaption>Wheelchair being pushed from the side</figcaption>
</figure>

## How it works
In a regular castor wheel the swivel axis is vertical, so the wheel simply follows the direction of travel. When the swivel axis is tilted sideways (the cant angle), the wheel generates a lateral ground reaction force. When chosen appropriately, this cant angle can be used to generate a force that counteracts the turn caused by pushing the wheelchair from the side, meaning it can be pushed from beside the occupant without additional effort.

During my MSc thesis at TU Delft, supervised by Heike Vallery, I developed a three-dimensional dynamic model of such a castor wheel, which predicts how its dimensions and its rake, cant and bank angles generate this force. In treadmill experiments, we confirmed that the force is proportional to the normal force on the wheel and to the cant angle, providing us with a simple equation that can be used to pick the cant angle. Choosing a suitable cant angle therefore lets this force cancel the turning moment caused by pushing from the side.

![Overview of wheelchair castor wheel](/assets/projects/wheelchair-castor-wheel-overview.svg)

## Ziggy mobility
This project led to the formation of [Ziggy Mobility](https://www.ziggy-mobility.nl/), a startup company led by Lucy Bennett and Job Sesink that aims to bring a wheelchair that can be pushed from the side to the market. Follow the progress on [the Ziggy Mobility LinkedIn page](https://www.linkedin.com/company/ziggy-mobility/) or the [Website](https://www.ziggy-mobility.nl/).

## Publication and resources
- **Paper (open access):** Leeuwis M, Sesink J, Bennett L, Schippers E, Vassen MW, Sterke BT, Poggensee KL, Vallery H (2024). [A slanted castor wheel enables pushing manual wheelchairs from the side to improve social interaction](https://doi.org/10.1371/journal.pone.0307759). *PLOS ONE* 19(9): e0307759.
- **Code and data:** [MATLAB model, experimental data and supplementary videos on 4TU.ResearchData](https://doi.org/10.4121/82afa4e1-bdf1-4bf4-8682-32e62f6c3d68.v1)
- **MSc thesis:** [The Dynamics of Non-upright Castor Wheels and Their Application for Pushing Wheelchairs from the Side](https://resolver.tudelft.nl/uuid:40db5c5a-225d-44c9-9447-93b7ccffac88) (TU Delft, 2022). The thesis includes a simulation of the complete wheelchair, which predicts how far it curves for a given wheelchair and castor wheel design; the paper focuses on validating the dynamics of the castor wheel itself.
- **Patent:** [NL2033392B1, *Wheelchair*](https://worldwide.espacenet.com/patent/search/family/084331279/publication/NL2033392B1?q=pn%3DNL2033392B1) (Espacenet)
- **Ziggy Mobility website** [Ziggy Mobility](https://www.ziggy-mobility.nl/)


