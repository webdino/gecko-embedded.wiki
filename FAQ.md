## FAQ
Project GEM (Gecko Embedded) に関するよくある質問と回答です:

Frequently asked question and answers about Project GEM (Gecko Embedded):

### Project Goal and Target
* Q: Will Mozilla make hardware?
  * A: No. We focus on Gecko as a commonly used component of the products. Mozilla make Gecko work on SoC and dev board. Each device makers will make their products leveraging our work.
* Q: Why not Raspberry Pi (or xxx board which is low cost and famous in Makers community)?
  * A: Raspberry Pi can be used only for prototyping. Their SoCs (Broadcom BCM2835, BCM2836, BCM2837) are not strictly limited to RPi but not widely available for embedded device usage. For most embedded devices, we need to use different SoCs and BSPs. We should focus on it.
* Q: Why embedded Linux and Yocto?
  * A: It's widely used and still growing in the embedded market.
* Q: Can we compete with Chromium (or xxx browser) in this area?
  * A: No browser engines are well-supported for OSS embedded Linux now. We can easily (actually already) become best browser for embedded Linux. We have great opportunity here.

### Technologies
* Q: Why Wayland?
  * A: Embedded SoCs are switching from X11 to Wayland (since their largest market, automotive such as AGL use it). Especially for RZ/G, we can use GPU acceleration with EGL only on Wayland. We need to support Wayland if we want to expand Gecko to RZ/G platform.
* Q: How about WebRTC, WebGL etc support?
  * A: Common use-cases of embedded devices don't require it. We can start with just HMI platform as a MVP (Minimum Valuable Products). No license fee, easy to development, easy to connect with web services. Web platform is attractive when it works fast and stable. Of course, any contribution for these area is welcome and we can go forward once we realized MVP.

### Others
* Q: How about update and security?
  * A: It depends on the devices. Some devices will use Gecko just for HMI, not connect to the Web. Some will connect only to reviewed contents made by partners of the device provider. Device makers will select appropriate frequency (from no update to every 6-8 weeks updates) and timing depending on their usage of Gecko engine.
* Q: How about development support for device makers?
  * A: There are some companies who join the community and can support development both for initial development and long-term support. Mozilla need not support every single device makers directly. It's the eco-system we'll create with the industry and community.

### Your Question
* If you have any question, you can file new [issues](https://github.com/mozilla-japan/gecko-embedded/issues) to ask about it. Project members can answer to your question.