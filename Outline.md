Intro to Web Annotation

Annotation example: 
http://q.likesuccess.com/71/3546777-bible-falling-apart.jpg

Web today: 
https://mrsbcreativewriting.files.wordpress.com/2015/09/img_2832.jpg print-page, paste, annotate, share

Web page has media too:
https://www.ncbs.res.in/ncbs25/sandbox/oral_history/

Intro to model via examples
https://tbdinesh.github.io/rmll17annos/puppiesannotorious.html


    {
     "@context": "http://www.w3.org/ns/anno.jsonld",
     "id": "rmllannos4",
     "type": "Annotation",
     "bodyValue": "je ne sais quoi",
     "target": {
        "id": "https://tbdinesh.github.io/rmll17annos/puppiesannotorious_files/puppies.jpg#xywh=160,120,320,240",
        "type": "Image",
        "format": "image/jpeg"
      }
    }

or in more detail


    {
      "@context": "http://www.w3.org/ns/anno.jsonld",
      "id": "http://example.org/anno32",
      "type": "Annotation",
      "motivation": "commenting",
      "creator": {
        "id": "http://janastu.org/d0",
        "type": "Person",
        "name": "A. T Dinesh",
        "nick": "tbd"
      },
      "created": "2017-06-01T13:00:00Z",
      "generator": {
        "id": "http://swtr.us/antrs1",
        "type": "SoftwareAgent",
        "name": "Code v2.1",
        "homepage": "http://dash.swtr.us/"
      },
      "generated": "2017-06-01T14:13:28Z",
      "stylesheet": {
        "id": "http://janastu.org/swagger1",
        "type": "CssStylesheet"
      },
      "via": "https://tbdinesh.github.io/rmll17annos/puppiesannotorious.html",
      "body": [
        {
          "type": "TextualBody",
          "role": "tagging",
          "text": "love"
        },
        {
          "type": "TextualBody",
          "role": "describing",
          "text": "je ne sais quoi",
          "format": "text/plain",
          "language": "fr",
          }
      ],
      "target": {
        "type": "SpecificResource",
        "styleClass": "mystyle",
        "source": "https://tbdinesh.github.io/rmll17annos/puppiesannotorious_files/puppies.jpg",
        "selector": {
          "type": "FragmentSelector",
          "conformsTo": "http://www.w3.org/TR/media-frags/",
          "value": "xywh=160,120,320,240"
        }
      }
    }



Building blocks 
   - annotating for self
   - sharing an annotation as a message
   - protocol server and common repos
        eg: dash.swtr.us 
   - public services
        eg: hyp.is
   - domain specific public services
        eg: mitan.in/bcp/raika

Layers of annotation
   - comment like and highlight
   - content for domain like heritage
   - multi layers .. structuring and transformation

Examples and discussion
   - motivation 
   - domain specific vocab
   - heritage (heritago)
   - fire safety a11y
   - mitan.in/bcp?
   - anthill?
   - ...

