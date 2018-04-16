# Table of available intent processors

| Name | Install name | Desc |
| --- | --- | --- |
| [Adapt](https://github.com/Charyf/charyf-adapt-processor) | adapt | Works offline. Support for keyword or regex entities. Require **python** in order to work (Wrapper of python library [Mycroft/adapt](https://github.com/MycroftAI/adapt)) |
| [Wit.AI](https://github.com/Charyf/witai-charyf) | wit | Uses [Wit.AI](http://wit.ai/) to determine predefined intents for desired app. Intents are defined online and Charyf calls the API using your defined APP access key |

Install name is the name of the strategy used with ``--intent-processors=`` argument during project generation.

---

# Note

Intent processors determines the intent of the utterance and tags all known entities inside. 
Entity is a hash containing a its value and other metadata.

``WHat is the weather today in Brno?``

Example entities:
```ruby
{
  'location' => {
    value: Brno
  },
  'datetime' => {
    value: # current day as Timestamp,
    grain: 'day'
}
```

# Contract

TODO - define strategy contract here