https://frame.work

## I'll never buy Framework hardware again

- https://poolp.org/posts/2026-11-20/ill-never-buy-framework-hardware-again/
- https://news.ycombinator.com/item?id=50576855

## Podcast

- 2025-03-24 Framework's Matt Hartley
  - https://coder.show/612
- QA about future
  - https://www.youtube.com/watch?v=os_fHy1mB_M

## $1800 Framework Laptop is noisy and gets hot also at BIOS

- https://www.youtube.com/watch?v=5lYdFxJQd_c

## Framework 13 AMD Setup with FreeBSD

- https://euroquis.nl/freebsd/2025/03/16/framework.html
- https://news.ycombinator.com/item?id=43471096

## Other desktops

- 128GB RAM Ryzen AI MAX+, $1699 – Bosman Undercuts All Other Local LLM Mini-PCs
  - https://www.hardware-corner.net/bosman-m5-local-llm-mini-pc-20250525/
  - https://news.ycombinator.com/item?id=44088055

## Framework Desktop Cluster

- https://www.youtube.com/watch?v=N5xhOqlvRh4
- https://github.com/geerlingguy/ollama-benchmark/issues/21

I agree with the creator of that video, that clustering many computers is too complex,
there may not be any speed benefit at all. There is networking overhead making this slower,
it is hard to divide AI models to many computers, etc.
It is much better to use only one Framework Desktop computer that has enough RAM,
and use those AI models that fit to that 128 GB RAM of Framework Desktop.

Currently Framework Desktop is the best, cheapest, smallest, most quiet AI and gaming computer.

## Framework Desktop

- How to make the Framework Desktop run even quieter
  - https://noctua.at/en/how-to-make-the-framework-desktop-run-even-quieter
  - https://archive.is/3rTKn
  - https://news.ycombinator.com/item?id=45266039
  - https://archive.is/Tsuvq
- Video
  - https://frame.work/framework-event
  - Framework (2nd Gen) Event | 2025 Launch Event https://www.youtube.com/watch?v=dnCGwii7FqY
  - Linus Tech Tips https://www.youtube.com/watch?v=-lErGZZgUbY
  - Adam Savage https://www.youtube.com/watch?v=wlFd-9Ma6rs
- is competitor to Mac Mini
- uses mostly standard parts
- NVME drives can be changed
- this special AMD chip can use your system memory for the GPU, to run legit, state-of-the-art AI models like Llama 70B right on your desk with up to 96GB of graphics addressable memory and a 256-bit memory bus, like Apple Silicon
- 128 GB RAM is soldered, because it was not yet technically possible to have memory slots with upgradeable amount of RAM
- Can run all games

Q: Is there yet any alternatives? What other PC has biggest amount of GPU RAM and is able to run biggest AI models?

A: https://forum.lunduke.com/t/framework-website-has-a-line/614/97

Sure, there are other PC desktops where it’s possible to have slots to upgrade to have more RAM. But that RAM is usually for running many VMs, it can not be used as GPU RAM.

I think it’s going to challenge the Mac Studio, though clearly it can and will challenge both. As much as I love Macs, the price differential for 128gig is substantial. Maybe the performance of Apple’s best chips will make Mac worth the charge for some folks.

But for LLM, I am not using any Mac specific software. Having lots of ram and nvme at market prices, user installable - would put this box ahead of a Mac for me,

Let’s see what the competitors come out in the Q3 timeframe. It’s the AMD chip that’s providing the magic and many companies will put out offerings

Q: For running big AI models, solution is not a networked cluster. Solution is to add more GPU RAM to be able to run biggest models at same PC desktop.

A: That’s what these APUs are facillitating. I think 32gig ram or so is the max on a Nvidia 4090,5090. While the NVIDIA cards are MUCH faster then Apple and likely AMD’s APU - the ram is the limiting factor for larger models. Plus the NVIDIA 5090 by itself costs as much as this Framework desktop

A: https://forum.lunduke.com/t/framework-website-has-a-line/614/101

On [Reddit](https://www.redditmedia.com/r/LocalLLaMA/comments/1hax4ue/llama_32_3b_and_llama_33_70b_models_on_a_mac_mini/?ref=readnext), I found some results on an M4 Pro. Summarized below – and probably not super comparable to the other one which looked more methodical.

Summary:

- Llama 3.2 3B Instruct, Q4 (MLX format, LM Studio): 102–105 Tok/sec
- Llama 3.2 3B, Q4_K_M (Ollama): 70–80 Tok/sec
- Llama 3.3 70B Instruct, Q3_K_L (LM Studio): 3–3.5 Tok/sec
- Llama 3.3 70B, Q4_K_M (Ollama): 5 Tok/sec

I’m no expert here…I understand frame time (ms)…tok/sec is probably like frames per second, but for LLMs…but I’d expect the Framework to be slower than this.

Q: https://forum.lunduke.com/t/framework-website-has-a-line/614/102

Asahi Linux does not yet work at M4.

My M1 Air has 16 GB RAM and 256 GB internal storage:

- It can dual boot Asahi Linux, but it can not yet use external display with USB-C adapter,
- Asahi Linux can not yet boot from external storage. But it reads external harddrivers etc with USB-C adapter that has 2 HDMI, 2 USB3, 2 USB2, USB-C, Ethernet. But, Asahi Linux does not yet support those USB-C HDMI, that feature will probably come sometime in near future.
- I have installed macOS to external 2 TB SSD disk T7 Shield, so that I can boot macOS from it with more disk space.
- Sometimes power cable does not load battery, when connected to external USB-C, so I need to remove and add power cable back to external USB-C. That can cause internal battery to use all from battery and M1 Air to shutoff.

Q: https://forum.lunduke.com/t/framework-website-has-a-line/614/103

For me, running AI models would not be the only use case. Framework desktop would also be benefit because:

- Being able to run newest games
- NVME drives can be changed and upgraded
- Power would stay on, no need to fight with power cable and battery like at M1 Air

A: https://forum.lunduke.com/t/framework-website-has-a-line/614/104

Yeah, I hear you there. I have a BeeLink mini-PC that I use to get my non-Mac fix – this particular machine looks pretty cool, and it looks recommendable for someone looking for a desktop machine. It has a nice design aesthetic, kinda like [Teenage Engineering](https://teenage.engineering/) vibes.

Q: https://forum.lunduke.com/t/framework-website-has-a-line/614/105

I have 32 GB RAM at my zBook laptop. It is not enough RAM to run Qubes OS with all software I usually use. I hope 128 GB RAM would be enough. I don’t know yet does Qubes OS work at Framework Desktop, I’ll try to find out.

## The Framework Laptop 13 has just been upgraded to AMD's Strix Point

- https://www.theverge.com/news/618769/framework-laptop-13-2025-amd-ryzen-ai-300-strix-point
- https://news.ycombinator.com/item?id=43241606

## RISC-V Mainboard for Framework Laptop 13 Available from $199

- https://www.omgubuntu.co.uk/2024/11/risc-v-mainboard-for-framework-laptop-13-available-from-199
- https://lunduke.locals.com/post/6356835/now-those-of-us-with-framework-13s-can-try-out-risc-v-mainboards-https-www-omgubuntu-co-uk-2024
- https://www.theregister.com/2024/11/18/riscv_framework_main_board/
- https://news.ycombinator.com/item?id=42177053

## Reduced noise

"In integrating this processor, we’ve redesigned our thermal system and tuned fan control algorithms to keep the system cooler while reducing noise."

https://frame.work/blog/introducing-the-new-framework-laptop-13-with-intel-core-ultra-series-1-processors

## Great keyboard

From someone at 2023-09-02:

This just in: The keyboard on the Macbook Pro 14 is TERRIBLE compared to the Framework Laptop keyboard. Just tried one in Best Buy. I was genuinely surprised at how bad it was. I think the fact that Framework has people designing their laptops that love computers and use them seriously has benefitted their product line significantly. 

***

https://arstechnica.com/gadgets/2024/01/review-frameworks-laptop-16-is-unique-laudable-fascinating-and-flawed/

https://news.ycombinator.com/item?id=39274895
