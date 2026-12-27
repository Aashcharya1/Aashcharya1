<div align="center">
  <a href="https://aashcharya-portfolio.vercel.app/">
    <picture>
      <source media="(prefers-color-scheme: light)" srcset="https://readme-typing-svg.demolab.com/?font=Orbitron&amp;weight=900&amp;size=52&amp;duration=1250&amp;pause=2550&amp;color=722CC2&amp;center=true&amp;vCenter=true&amp;width=730&amp;height=91&amp;lines=AASHCHARYA+GORAKH&amp;repeat=false&amp;background=00000000">
      <img width="90%" src="https://readme-typing-svg.demolab.com/?font=Orbitron&amp;weight=900&amp;size=52&amp;duration=1250&amp;pause=2550&amp;color=C495FF&amp;center=true&amp;vCenter=true&amp;width=730&amp;height=91&amp;lines=AASHCHARYA+GORAKH&amp;repeat=false&amp;background=00000000" alt="Aashcharya Gorakh">
    </picture>
  </a>
  <br>
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://readme-typing-svg.demolab.com/?font=Chakra+Petch&amp;weight=700&amp;size=24&amp;duration=2000&amp;pause=2550&amp;color=A81D63&amp;center=true&amp;vCenter=true&amp;width=720&amp;height=42&amp;lines=SOFTWARE+ENGINEERING+++%2F+++QUANT+DEVELOPMENT%3BLOW-LATENCY+C%2B%2B+++%2F+++DISTRIBUTED+SYSTEMS%3BCOMPETITIVE+PROGRAMMING+++%2F+++GRAPH+ALGORITHMS&amp;repeat=true&amp;background=00000000">
    <img width="84%" src="https://readme-typing-svg.demolab.com/?font=Chakra+Petch&amp;weight=700&amp;size=24&amp;duration=2000&amp;pause=2550&amp;color=F38AC9&amp;center=true&amp;vCenter=true&amp;width=720&amp;height=42&amp;lines=SOFTWARE+ENGINEERING+++%2F+++QUANT+DEVELOPMENT%3BLOW-LATENCY+C%2B%2B+++%2F+++DISTRIBUTED+SYSTEMS%3BCOMPETITIVE+PROGRAMMING+++%2F+++GRAPH+ALGORITHMS&amp;repeat=true&amp;background=00000000" alt="Low-latency C++ · Quant development · Competitive programming">
  </picture>
  <p><strong>Computer Science at IIT Jodhpur ’27</strong> &nbsp; / &nbsp; Former Software Engineer Intern at <strong>MongoDB</strong></p>
  <p>
    <a href="https://aashcharya-portfolio.vercel.app/">Portfolio</a> ·
    <a href="https://www.linkedin.com/in/aashcharya-gorakh-a764a2287/">LinkedIn</a> ·
    <a href="https://leetcode.com/u/aashcharya/">LeetCode</a> ·
    <a href="https://codeforces.com/profile/aashcharyagorakh">Codeforces</a>
  </p>
</div>

<table align="center">
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="#quant-and-systems"><img src="https://raw.githubusercontent.com/kpab/three-readme/9aec2b384396b8006bf7b3faea267d3e2e69a644/assets/crystal.svg" width="255" alt="Spinning violet crystal. Jump to projects."><br><strong>Projects</strong></a>
      <br><sub>1.5M+ msg/s</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="#competitive-programming"><img src="https://raw.githubusercontent.com/kpab/three-readme/9aec2b384396b8006bf7b3faea267d3e2e69a644/assets/torus.svg" width="255" alt="Rotating pink torus. Jump to contest results."><br><strong>Contests</strong></a>
      <br><sub>1,500+ solves</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="https://gitcity.natrajx.in/Aashcharya1"><img src="https://raw.githubusercontent.com/kpab/three-readme/9aec2b384396b8006bf7b3faea267d3e2e69a644/assets/icosahedron.svg" width="255" alt="Rotating wireframe icosahedron. Open the interactive GitCity skyline."><br><strong>3D skyline</strong></a>
      <br><sub>My commits</sub>
    </td>
  </tr>
</table>

## Quant and systems

I work mostly in **C++ and C**. Two questions I keep coming back to are how fast an order can match and how few hops a message needs to cross a network.

### KESTREL &nbsp; · &nbsp; C++ limit order book and market maker

My matching engine processed **over 1.5 million messages per second** with **p99 latency below 1.8 µs** in synthetic benchmarks. I built a simulator to test hedging and risk checks across **10,000+ market scenarios**.

<details>
<summary><strong>Open the 3D falcon</strong> &nbsp; · &nbsp; Drag to rotate, scroll to zoom</summary>

```stl
solid kestrel
  facet normal -0.5518 -0.2242 -0.8033
    outer loop
      vertex -4.22 -28.21 -12.23
      vertex -0.05 -24.25 -16.2
      vertex 0 -32.22 -14.01
    endloop
  endfacet
  facet normal -0.7929 0.3078 -0.5259
    outer loop
      vertex -4.22 -28.21 -12.23
      vertex -4.04 -22.74 -9.3
      vertex -0.05 -24.25 -16.2
    endloop
  endfacet
  facet normal -0.7752 -0.5383 -0.3305
    outer loop
      vertex -8.13 -16.34 -10.13
      vertex -0.05 -24.25 -16.2
      vertex -4.04 -22.74 -9.3
    endloop
  endfacet
  facet normal -0.7035 -0.6729 -0.2284
    outer loop
      vertex -5 -29 -7.5
      vertex -4.22 -28.21 -12.23
      vertex -0.01 -34.2 -7.55
    endloop
  endfacet
  facet normal -0.534 -0.5189 0.6675
    outer loop
      vertex -5 -29 -7.5
      vertex -0.01 -34.2 -7.55
      vertex 0 -29 -3.5
    endloop
  endfacet
  facet normal -0.9835 0.1094 -0.1439
    outer loop
      vertex -4.22 -28.21 -12.23
      vertex -5 -29 -7.5
      vertex -4.04 -22.74 -9.3
    endloop
  endfacet
  facet normal -0.7884 0.2786 0.5484
    outer loop
      vertex -5 -29 -7.5
      vertex 0 -21.15 -4.3
      vertex -4.04 -22.74 -9.3
    endloop
  endfacet
  facet normal -0.6954 -0.2944 0.6555
    outer loop
      vertex -5.15 -18.27 -8.47
      vertex -4.04 -22.74 -9.3
      vertex 0 -21.15 -4.3
    endloop
  endfacet
  facet normal -0.6227 0.0793 0.7784
    outer loop
      vertex -5 -29 -7.5
      vertex 0 -29 -3.5
      vertex 0 -21.15 -4.3
    endloop
  endfacet
  facet normal -0.7301 -0.2613 -0.6314
    outer loop
      vertex -8.13 -16.34 -10.13
      vertex 0 -14 -20.5
      vertex -0.05 -24.25 -16.2
    endloop
  endfacet
  facet normal -0.7838 -0.0263 -0.6204
    outer loop
      vertex -8.13 -16.34 -10.13
      vertex -6.29 -6.31 -12.88
      vertex 0 -14 -20.5
    endloop
  endfacet
  facet normal -0.6709 0.1672 -0.7225
    outer loop
      vertex -6.29 -6.31 -12.88
      vertex 0.24 12.59 -14.57
      vertex 0 -14 -20.5
    endloop
  endfacet
  facet normal -0.6015 -0.2877 0.7453
    outer loop
      vertex -8.13 -16.34 -10.13
      vertex -4.04 -22.74 -9.3
      vertex -5.15 -18.27 -8.47
    endloop
  endfacet
  facet normal -0.6263 0.0086 0.7795
    outer loop
      vertex -5.15 -18.27 -8.47
      vertex 0 -21.15 -4.3
      vertex -5.37 -12.55 -8.71
    endloop
  endfacet
  facet normal -0.5892 0.0458 0.8067
    outer loop
      vertex -5.37 -12.55 -8.71
      vertex 0 -21.15 -4.3
      vertex 0 0 -5.5
    endloop
  endfacet
  facet normal -0.672 0.0999 0.7338
    outer loop
      vertex -5.37 -12.55 -8.71
      vertex 0 0 -5.5
      vertex -5.81 5.58 -11.58
    endloop
  endfacet
  facet normal 0.1456 0.1017 -0.9841
    outer loop
      vertex -6.29 -6.31 -12.88
      vertex -5.81 5.58 -11.58
      vertex -3.91 11.47 -10.69
    endloop
  endfacet
  facet normal -0.6973 0.1788 -0.6942
    outer loop
      vertex -6.29 -6.31 -12.88
      vertex -3.91 11.47 -10.69
      vertex 0.24 12.59 -14.57
    endloop
  endfacet
  facet normal 0.0294 0.0578 0.9979
    outer loop
      vertex -5 26 -11.5
      vertex -3.91 11.47 -10.69
      vertex -0.91 17.19 -11.11
    endloop
  endfacet
  facet normal -0.6692 0.1047 0.7356
    outer loop
      vertex -5.81 5.58 -11.58
      vertex 0 0 -5.5
      vertex -3.91 11.47 -10.69
    endloop
  endfacet
  facet normal -0.4228 0.25 0.8711
    outer loop
      vertex 0 0 -5.5
      vertex 1.01 17.63 -10.07
      vertex -3.91 11.47 -10.69
    endloop
  endfacet
  facet normal -0.5069 0.3245 0.7986
    outer loop
      vertex 1.01 17.63 -10.07
      vertex -0.91 17.19 -11.11
      vertex -3.91 11.47 -10.69
    endloop
  endfacet
  facet normal 0.0322 -0.0726 -0.9968
    outer loop
      vertex -9 35 -16.5
      vertex 0 39 -16.5
      vertex 0.24 12.59 -14.57
    endloop
  endfacet
  facet normal -0.6027 -0.3117 -0.7346
    outer loop
      vertex -9 35 -16.5
      vertex 0.24 12.59 -14.57
      vertex -3.91 11.47 -10.69
    endloop
  endfacet
  facet normal -0.8039 -0.0272 0.5942
    outer loop
      vertex -9 35 -16.5
      vertex -3.91 11.47 -10.69
      vertex -5 26 -11.5
    endloop
  endfacet
  facet normal 0.3639 0.2091 0.9077
    outer loop
      vertex -5 26 -11.5
      vertex -0.91 17.19 -11.11
      vertex 0 39 -16.5
    endloop
  endfacet
  facet normal -0.1839 0.4137 0.8917
    outer loop
      vertex -9 35 -16.5
      vertex -5 26 -11.5
      vertex 0 39 -16.5
    endloop
  endfacet
  facet normal 0.5477 -0.2185 -0.8076
    outer loop
      vertex -0.05 -24.25 -16.2
      vertex 4.22 -28.22 -12.23
      vertex 0 -32.22 -14.01
    endloop
  endfacet
  facet normal 0.7801 0.2788 -0.5601
    outer loop
      vertex -0.05 -24.25 -16.2
      vertex 4.01 -22.47 -9.66
      vertex 4.22 -28.22 -12.23
    endloop
  endfacet
  facet normal 0.7423 -0.6005 -0.2973
    outer loop
      vertex -0.05 -24.25 -16.2
      vertex 7.55 -18.06 -9.73
      vertex 4.01 -22.47 -9.66
    endloop
  endfacet
  facet normal 0.7024 -0.6746 -0.2271
    outer loop
      vertex 5 -29 -7.5
      vertex -0.01 -34.2 -7.55
      vertex 4.22 -28.22 -12.23
    endloop
  endfacet
  facet normal 0.5335 -0.5204 0.6668
    outer loop
      vertex 0 -29 -3.5
      vertex -0.01 -34.2 -7.55
      vertex 5 -29 -7.5
    endloop
  endfacet
  facet normal 0.9842 0.101 -0.1456
    outer loop
      vertex 4.22 -28.22 -12.23
      vertex 4.01 -22.47 -9.66
      vertex 5 -29 -7.5
    endloop
  endfacet
  facet normal 0.7986 0.2947 0.5249
    outer loop
      vertex 0 -21.15 -4.3
      vertex 5 -29 -7.5
      vertex 4.01 -22.47 -9.66
    endloop
  endfacet
  facet normal 0.6978 -0.3701 0.6132
    outer loop
      vertex 5.29 -18.88 -8.95
      vertex 0 -21.15 -4.3
      vertex 4.01 -22.47 -9.66
    endloop
  endfacet
  facet normal -0.4152 -0.2921 0.8615
    outer loop
      vertex 5.29 -18.88 -8.95
      vertex 30.74 -25.21 1.17
      vertex 5.17 -16.35 -8.15
    endloop
  endfacet
  facet normal 0.6227 0.0793 0.7784
    outer loop
      vertex 0 -29 -3.5
      vertex 5 -29 -7.5
      vertex 0 -21.15 -4.3
    endloop
  endfacet
  facet normal 0.0367 -0.74 -0.6716
    outer loop
      vertex 5.29 -18.88 -8.95
      vertex 7.55 -18.06 -9.73
      vertex 36.97 -28 2.83
    endloop
  endfacet
  facet normal -0.4245 -0.4981 0.7561
    outer loop
      vertex 5.29 -18.88 -8.95
      vertex 36.97 -28 2.83
      vertex 30.74 -25.21 1.17
    endloop
  endfacet
  facet normal 0.2632 -0.3546 -0.8972
    outer loop
      vertex 7.55 -18.06 -9.73
      vertex 41.39 -23.91 2.51
      vertex 36.97 -28 2.83
    endloop
  endfacet
  facet normal 0.7406 -0.263 -0.6183
    outer loop
      vertex -0.05 -24.25 -16.2
      vertex 0 -14 -20.5
      vertex 7.55 -18.06 -9.73
    endloop
  endfacet
  facet normal 0.8041 -0.0704 -0.5903
    outer loop
      vertex 0 -14 -20.5
      vertex 6.28 -6.41 -12.85
      vertex 7.55 -18.06 -9.73
    endloop
  endfacet
  facet normal -0.2004 -0.2738 -0.9407
    outer loop
      vertex 7.55 -18.06 -9.73
      vertex 6.28 -6.41 -12.85
      vertex 8 -2 -14.5
    endloop
  endfacet
  facet normal 0.684 0.1529 -0.7132
    outer loop
      vertex 0 -14 -20.5
      vertex 0.24 12.59 -14.57
      vertex 6.28 -6.41 -12.85
    endloop
  endfacet
  facet normal -0.7437 0.0404 -0.6673
    outer loop
      vertex 8 -2 -14.5
      vertex 6.28 -6.41 -12.85
      vertex 5.75 5.81 -11.52
    endloop
  endfacet
  facet normal 0.4098 -0.3154 0.8559
    outer loop
      vertex 7.55 -18.06 -9.73
      vertex 5.29 -18.88 -8.95
      vertex 4.01 -22.47 -9.66
    endloop
  endfacet
  facet normal 0.6927 -0.1874 0.6965
    outer loop
      vertex 5.29 -18.88 -8.95
      vertex 5.17 -16.35 -8.15
      vertex 0 -21.15 -4.3
    endloop
  endfacet
  facet normal 0.5684 0.0466 0.8214
    outer loop
      vertex 0 -21.15 -4.3
      vertex 5.17 -16.35 -8.15
      vertex 0 0 -5.5
    endloop
  endfacet
  facet normal -0.4217 -0.3351 0.8425
    outer loop
      vertex 5.17 -16.35 -8.15
      vertex 34.24 -17.48 5.95
      vertex 15 -12 -1.5
    endloop
  endfacet
  facet normal -0.5854 0.0915 0.8055
    outer loop
      vertex 5.17 -16.35 -8.15
      vertex 15 -12 -1.5
      vertex 11.38 -6.11 -4.8
    endloop
  endfacet
  facet normal 0.6731 0.0939 0.7336
    outer loop
      vertex 5.17 -16.35 -8.15
      vertex 5.75 5.81 -11.52
      vertex 0 0 -5.5
    endloop
  endfacet
  facet normal -0.6311 0.1327 0.7642
    outer loop
      vertex 5.17 -16.35 -8.15
      vertex 11.38 -6.11 -4.8
      vertex 5.75 5.81 -11.52
    endloop
  endfacet
  facet normal -0.3032 0.3171 0.8986
    outer loop
      vertex 15 -12 -1.5
      vertex 15.92 -6.53 -3.12
      vertex 11.38 -6.11 -4.8
    endloop
  endfacet
  facet normal 0.2833 -0.2803 -0.9172
    outer loop
      vertex 7.55 -18.06 -9.73
      vertex 8 -2 -14.5
      vertex 41.39 -23.91 2.51
    endloop
  endfacet
  facet normal -0.0457 -0.3169 -0.9474
    outer loop
      vertex 42 -15 -0.5
      vertex 41.39 -23.91 2.51
      vertex 27.05 0.58 -4.99
    endloop
  endfacet
  facet normal 0.4402 -0.026 -0.8975
    outer loop
      vertex 41.39 -23.91 2.51
      vertex 8 -2 -14.5
      vertex 21.08 3.34 -8.24
    endloop
  endfacet
  facet normal -0.0305 0.2885 0.957
    outer loop
      vertex 15 -12 -1.5
      vertex 23.71 5.47 -6.49
      vertex 15.92 -6.53 -3.12
    endloop
  endfacet
  facet normal -0.2596 0.2858 0.9225
    outer loop
      vertex 15 -12 -1.5
      vertex 25.75 -6.82 -0.08
      vertex 20.93 -6.55 -1.52
    endloop
  endfacet
  facet normal -0.3901 0.4274 0.8156
    outer loop
      vertex 15 -12 -1.5
      vertex 20.93 -6.55 -1.52
      vertex 23.71 5.47 -6.49
    endloop
  endfacet
  facet normal -0.271 0.313 0.9103
    outer loop
      vertex 15 -12 -1.5
      vertex 30.65 -6.91 1.41
      vertex 25.75 -6.82 -0.08
    endloop
  endfacet
  facet normal -0.2323 0.3998 0.8867
    outer loop
      vertex 15.92 -6.53 -3.12
      vertex 23.71 5.47 -6.49
      vertex 19.17 6.38 -8.09
    endloop
  endfacet
  facet normal -0.2412 0.4031 0.8828
    outer loop
      vertex 20.93 -6.55 -1.52
      vertex 25.75 -6.82 -0.08
      vertex 25.96 3.49 -4.73
    endloop
  endfacet
  facet normal 0.7833 0.2423 0.5725
    outer loop
      vertex 25.75 -6.82 -0.08
      vertex 27.05 0.58 -4.99
      vertex 25.96 3.49 -4.73
    endloop
  endfacet
  facet normal 0.4834 0.015 -0.8753
    outer loop
      vertex 41.39 -23.91 2.51
      vertex 21.08 3.34 -8.24
      vertex 27.05 0.58 -4.99
    endloop
  endfacet
  facet normal 0.3568 0.074 -0.9313
    outer loop
      vertex 42 -15 -0.5
      vertex 27.05 0.58 -4.99
      vertex 33.42 1.08 -2.51
    endloop
  endfacet
  facet normal -0.2583 0.4112 0.8742
    outer loop
      vertex 25.75 -6.82 -0.08
      vertex 30.65 -6.91 1.41
      vertex 31.07 -0.31 -1.57
    endloop
  endfacet
  facet normal 0.3562 0.0736 -0.9315
    outer loop
      vertex 42 -15 -0.5
      vertex 33.42 1.08 -2.51
      vertex 39.3 0.97 -0.27
    endloop
  endfacet
  facet normal -0.3852 -0.3529 0.8527
    outer loop
      vertex 30.74 -25.21 1.17
      vertex 36.97 -28 2.83
      vertex 34.24 -17.48 5.95
    endloop
  endfacet
  facet normal -0.4222 -0.3307 0.844
    outer loop
      vertex 5.17 -16.35 -8.15
      vertex 30.74 -25.21 1.17
      vertex 34.24 -17.48 5.95
    endloop
  endfacet
  facet normal -0.433 -0.5596 0.7067
    outer loop
      vertex 15 -12 -1.5
      vertex 34.24 -17.48 5.95
      vertex 28.93 -15.48 4.28
    endloop
  endfacet
  facet normal -0.2812 0.355 0.8916
    outer loop
      vertex 15 -12 -1.5
      vertex 28.93 -15.48 4.28
      vertex 30.65 -6.91 1.41
    endloop
  endfacet
  facet normal -0.4378 0.3633 0.8224
    outer loop
      vertex 28.93 -15.48 4.28
      vertex 37.16 2.61 0.67
      vertex 30.65 -6.91 1.41
    endloop
  endfacet
  facet normal 0.1253 0.4016 0.9072
    outer loop
      vertex 31.07 -0.31 -1.57
      vertex 30.65 -6.91 1.41
      vertex 33.42 1.08 -2.51
    endloop
  endfacet
  facet normal 0.5164 -0.6054 -0.6057
    outer loop
      vertex 36.97 -28 2.83
      vertex 41.39 -23.91 2.51
      vertex 53 -19 7.5
    endloop
  endfacet
  facet normal 0.483 -0.3097 -0.819
    outer loop
      vertex 42 -15 -0.5
      vertex 53 -19 7.5
      vertex 41.39 -23.91 2.51
    endloop
  endfacet
  facet normal 0.5677 -0.0777 -0.8195
    outer loop
      vertex 42 -15 -0.5
      vertex 49 -12.37 4.1
      vertex 53 -19 7.5
    endloop
  endfacet
  facet normal -0.1246 -0.3117 0.942
    outer loop
      vertex 36.97 -28 2.83
      vertex 73 11 20.5
      vertex 34.24 -17.48 5.95
    endloop
  endfacet
  facet normal 0.5428 0.0237 -0.8395
    outer loop
      vertex 42 -15 -0.5
      vertex 46.88 2.17 3.14
      vertex 49 -12.37 4.1
    endloop
  endfacet
  facet normal 0.3983 0.0805 -0.9137
    outer loop
      vertex 42 -15 -0.5
      vertex 39.3 0.97 -0.27
      vertex 46.88 2.17 3.14
    endloop
  endfacet
  facet normal 0.2237 0.0942 -0.9701
    outer loop
      vertex 51 -13 4.5
      vertex 49 -12.37 4.1
      vertex 53.93 3.31 6.76
    endloop
  endfacet
  facet normal 0.4558 0.0077 -0.8901
    outer loop
      vertex 49 -12.37 4.1
      vertex 46.88 2.17 3.14
      vertex 53.93 3.31 6.76
    endloop
  endfacet
  facet normal -0.3173 -0.0519 0.9469
    outer loop
      vertex 28.93 -15.48 4.28
      vertex 34.24 -17.48 5.95
      vertex 73 11 20.5
    endloop
  endfacet
  facet normal 0.5941 -0.0531 -0.8026
    outer loop
      vertex 53 -19 7.5
      vertex 49 -12.37 4.1
      vertex 60.06 5.71 11.09
    endloop
  endfacet
  facet normal -0.2547 -0.2092 0.9441
    outer loop
      vertex 51 -13 4.5
      vertex 60.06 5.71 11.09
      vertex 49 -12.37 4.1
    endloop
  endfacet
  facet normal -0.5141 0.3867 0.7656
    outer loop
      vertex 28.93 -15.48 4.28
      vertex 73 11 20.5
      vertex 37.16 2.61 0.67
    endloop
  endfacet
  facet normal -0.0715 -0.3561 0.9317
    outer loop
      vertex 36.97 -28 2.83
      vertex 53 -19 7.5
      vertex 73 11 20.5
    endloop
  endfacet
  facet normal 0.6022 -0.0563 -0.7964
    outer loop
      vertex 53 -19 7.5
      vertex 60.06 5.71 11.09
      vertex 73 11 20.5
    endloop
  endfacet
  facet normal 0.0824 0.3759 -0.923
    outer loop
      vertex 8 -2 -14.5
      vertex 5.75 5.81 -11.52
      vertex 7.6 2.36 -12.76
    endloop
  endfacet
  facet normal 0.5839 0.1128 -0.804
    outer loop
      vertex 6.28 -6.41 -12.85
      vertex 0.24 12.59 -14.57
      vertex 5.75 5.81 -11.52
    endloop
  endfacet
  facet normal 0.733 0.3275 -0.5962
    outer loop
      vertex 5.75 5.81 -11.52
      vertex 0.24 12.59 -14.57
      vertex 3.91 11.13 -10.86
    endloop
  endfacet
  facet normal 0.1857 0.419 -0.8888
    outer loop
      vertex 7.6 2.36 -12.76
      vertex 5.75 5.81 -11.52
      vertex 12.8 5.57 -10.16
    endloop
  endfacet
  facet normal 0.2274 0.3789 -0.8971
    outer loop
      vertex 8 -2 -14.5
      vertex 7.6 2.36 -12.76
      vertex 14.33 3.15 -10.72
    endloop
  endfacet
  facet normal 0.3259 0.2654 -0.9074
    outer loop
      vertex 8 -2 -14.5
      vertex 14.33 3.15 -10.72
      vertex 21.08 3.34 -8.24
    endloop
  endfacet
  facet normal 0.6501 0.132 0.7483
    outer loop
      vertex 0 0 -5.5
      vertex 5.75 5.81 -11.52
      vertex 3.91 11.13 -10.86
    endloop
  endfacet
  facet normal 0.5945 0.1697 0.786
    outer loop
      vertex 0 0 -5.5
      vertex 3.91 11.13 -10.86
      vertex 1.01 17.63 -10.07
    endloop
  endfacet
  facet normal -0.2438 0.3864 0.8896
    outer loop
      vertex 11.38 -6.11 -4.8
      vertex 19.17 6.38 -8.09
      vertex 5.75 5.81 -11.52
    endloop
  endfacet
  facet normal -0.2839 0.4059 0.8687
    outer loop
      vertex 11.38 -6.11 -4.8
      vertex 15.92 -6.53 -3.12
      vertex 19.17 6.38 -8.09
    endloop
  endfacet
  facet normal 0.1684 0.6247 -0.7625
    outer loop
      vertex 5.75 5.81 -11.52
      vertex 19.17 6.38 -8.09
      vertex 12.8 5.57 -10.16
    endloop
  endfacet
  facet normal 0.2458 0.3634 -0.8986
    outer loop
      vertex 12.8 5.57 -10.16
      vertex 19.17 6.38 -8.09
      vertex 14.33 3.15 -10.72
    endloop
  endfacet
  facet normal 0.3681 0.2751 -0.8881
    outer loop
      vertex 21.08 3.34 -8.24
      vertex 19.17 6.38 -8.09
      vertex 23.71 5.47 -6.49
    endloop
  endfacet
  facet normal -0.7476 0.4829 0.4559
    outer loop
      vertex 33.42 1.08 -2.51
      vertex 30.65 -6.91 1.41
      vertex 44.01 15.89 -0.83
    endloop
  endfacet
  facet normal 0.3499 -0.1452 -0.9255
    outer loop
      vertex 33.42 1.08 -2.51
      vertex 44.01 15.89 -0.83
      vertex 39.3 0.97 -0.27
    endloop
  endfacet
  facet normal -0.2005 0.2115 0.9566
    outer loop
      vertex 44.01 15.89 -0.83
      vertex 30.65 -6.91 1.41
      vertex 37.16 2.61 0.67
    endloop
  endfacet
  facet normal 0.222 0.6866 -0.6923
    outer loop
      vertex 37.16 2.61 0.67
      vertex 43.49 3.83 3.91
      vertex 39.3 0.97 -0.27
    endloop
  endfacet
  facet normal 0.418 -0.0654 -0.9061
    outer loop
      vertex 39.3 0.97 -0.27
      vertex 50.86 14.58 4.08
      vertex 46.88 2.17 3.14
    endloop
  endfacet
  facet normal 0.3516 -0.076 0.9331
    outer loop
      vertex 39.3 0.97 -0.27
      vertex 44.01 15.89 -0.83
      vertex 37.16 2.61 0.67
    endloop
  endfacet
  facet normal -0.7561 0.5119 0.4077
    outer loop
      vertex 39.3 0.97 -0.27
      vertex 43.49 3.83 3.91
      vertex 50.86 14.58 4.08
    endloop
  endfacet
  facet normal 0.1608 -0.1257 0.9789
    outer loop
      vertex 46.88 2.17 3.14
      vertex 50.86 14.58 4.08
      vertex 43.49 3.83 3.91
    endloop
  endfacet
  facet normal 0.2041 0.7229 -0.6601
    outer loop
      vertex 43.49 3.83 3.91
      vertex 54.47 5.47 9.1
      vertex 46.88 2.17 3.14
    endloop
  endfacet
  facet normal -0.665 0.2766 0.6938
    outer loop
      vertex 46.88 2.17 3.14
      vertex 54.47 5.47 9.1
      vertex 58.01 14.76 8.79
    endloop
  endfacet
  facet normal 0.4575 -0.0054 -0.8892
    outer loop
      vertex 46.88 2.17 3.14
      vertex 58.01 14.76 8.79
      vertex 53.93 3.31 6.76
    endloop
  endfacet
  facet normal 0.2197 0.6905 -0.6892
    outer loop
      vertex 37.16 2.61 0.67
      vertex 73 11 20.5
      vertex 43.49 3.83 3.91
    endloop
  endfacet
  facet normal 0.5127 0.0268 -0.8582
    outer loop
      vertex 51 -13 4.5
      vertex 53.93 3.31 6.76
      vertex 65.33 13.85 13.9
    endloop
  endfacet
  facet normal 0.0402 -0.3492 0.9362
    outer loop
      vertex 51 -13 4.5
      vertex 65.33 13.85 13.9
      vertex 60.06 5.71 11.09
    endloop
  endfacet
  facet normal 0.9301 -0.3508 0.1092
    outer loop
      vertex 53.93 3.31 6.76
      vertex 58.01 14.76 8.79
      vertex 54.47 5.47 9.1
    endloop
  endfacet
  facet normal -0.2975 0.7348 -0.6096
    outer loop
      vertex 53.93 3.31 6.76
      vertex 54.47 5.47 9.1
      vertex 65.33 13.85 13.9
    endloop
  endfacet
  facet normal 0.2319 0.6723 -0.7031
    outer loop
      vertex 43.49 3.83 3.91
      vertex 73 11 20.5
      vertex 54.47 5.47 9.1
    endloop
  endfacet
  facet normal -0.3291 -0.1107 0.9378
    outer loop
      vertex 54.47 5.47 9.1
      vertex 60.06 5.71 11.09
      vertex 65.33 13.85 13.9
    endloop
  endfacet
  facet normal 0.2142 0.6957 -0.6857
    outer loop
      vertex 54.47 5.47 9.1
      vertex 73 11 20.5
      vertex 60.06 5.71 11.09
    endloop
  endfacet
  facet normal 0.302 0.0189 0.9531
    outer loop
      vertex 3.91 11.13 -10.86
      vertex 5 26 -11.5
      vertex 1.01 17.63 -10.07
    endloop
  endfacet
  facet normal -0.0325 -0.0731 -0.9968
    outer loop
      vertex 0 39 -16.5
      vertex 9 35 -16.5
      vertex 0.24 12.59 -14.57
    endloop
  endfacet
  facet normal 0.6151 -0.3031 -0.7278
    outer loop
      vertex 9 35 -16.5
      vertex 3.91 11.13 -10.86
      vertex 0.24 12.59 -14.57
    endloop
  endfacet
  facet normal 0.8095 -0.0341 0.5862
    outer loop
      vertex 3.91 11.13 -10.86
      vertex 9 35 -16.5
      vertex 5 26 -11.5
    endloop
  endfacet
  facet normal -0.5065 0.3742 0.7768
    outer loop
      vertex 5 26 -11.5
      vertex -0.91 17.19 -11.11
      vertex 1.01 17.63 -10.07
    endloop
  endfacet
  facet normal -0.2979 0.2407 0.9238
    outer loop
      vertex 0 39 -16.5
      vertex -0.91 17.19 -11.11
      vertex 5 26 -11.5
    endloop
  endfacet
  facet normal 0.1839 0.4137 0.8917
    outer loop
      vertex 0 39 -16.5
      vertex 5 26 -11.5
      vertex 9 35 -16.5
    endloop
  endfacet
  facet normal -0.8748 -0.3778 0.3033
    outer loop
      vertex 0 -39 -13.5
      vertex -0.01 -34.2 -7.55
      vertex -4.22 -28.21 -12.23
    endloop
  endfacet
  facet normal -0.4414 -0.0673 -0.8948
    outer loop
      vertex 0 -39 -13.5
      vertex -4.22 -28.21 -12.23
      vertex 0 -32.22 -14.01
    endloop
  endfacet
  facet normal 0.8736 -0.3781 0.3065
    outer loop
      vertex 0 -39 -13.5
      vertex 4.22 -28.22 -12.23
      vertex -0.01 -34.2 -7.55
    endloop
  endfacet
  facet normal 0.4413 -0.0673 -0.8949
    outer loop
      vertex 0 -39 -13.5
      vertex 0 -32.22 -14.01
      vertex 4.22 -28.22 -12.23
    endloop
  endfacet
  facet normal 0.3276 0.2508 -0.9109
    outer loop
      vertex 14.33 3.15 -10.72
      vertex 19.17 6.38 -8.09
      vertex 21.08 3.34 -8.24
    endloop
  endfacet
  facet normal 0.3681 -0.2573 -0.8935
    outer loop
      vertex 27.05 0.58 -4.99
      vertex 31 8 -5.5
      vertex 33.42 1.08 -2.51
    endloop
  endfacet
  facet normal -0.7696 0.4414 0.4615
    outer loop
      vertex 27.05 0.58 -4.99
      vertex 25.75 -6.82 -0.08
      vertex 31 8 -5.5
    endloop
  endfacet
  facet normal -0.6193 0.4537 0.6408
    outer loop
      vertex 31 8 -5.5
      vertex 25.75 -6.82 -0.08
      vertex 36 12 -3.5
    endloop
  endfacet
  facet normal 0.1698 0.0859 0.9817
    outer loop
      vertex 31.07 -0.31 -1.57
      vertex 36 12 -3.5
      vertex 25.75 -6.82 -0.08
    endloop
  endfacet
  facet normal 0.3735 -0.0041 0.9276
    outer loop
      vertex 31.07 -0.31 -1.57
      vertex 33.42 1.08 -2.51
      vertex 36 12 -3.5
    endloop
  endfacet
  facet normal 0.4939 -0.1935 -0.8477
    outer loop
      vertex 33.42 1.08 -2.51
      vertex 31 8 -5.5
      vertex 36 12 -3.5
    endloop
  endfacet
  facet normal 0.2325 0.3564 -0.905
    outer loop
      vertex 7.6 2.36 -12.76
      vertex 12.8 5.57 -10.16
      vertex 14.33 3.15 -10.72
    endloop
  endfacet
  facet normal 0.4476 0.0881 0.8899
    outer loop
      vertex 27.05 0.58 -4.99
      vertex 28 11 -6.5
      vertex 25.96 3.49 -4.73
    endloop
  endfacet
  facet normal 0.4106 -0.1673 -0.8963
    outer loop
      vertex 27.05 0.58 -4.99
      vertex 21.08 3.34 -8.24
      vertex 28 11 -6.5
    endloop
  endfacet
  facet normal -0.7228 0.5615 0.4029
    outer loop
      vertex 21.08 3.34 -8.24
      vertex 23.71 5.47 -6.49
      vertex 28 11 -6.5
    endloop
  endfacet
  facet normal -0.546 0.4248 0.7221
    outer loop
      vertex 20.93 -6.55 -1.52
      vertex 28 11 -6.5
      vertex 23.71 5.47 -6.49
    endloop
  endfacet
  facet normal 0.3413 0.1268 0.9314
    outer loop
      vertex 20.93 -6.55 -1.52
      vertex 25.96 3.49 -4.73
      vertex 28 11 -6.5
    endloop
  endfacet
  facet normal -0.3532 0.0697 -0.933
    outer loop
      vertex -39.32 0.95 -0.31
      vertex -33.43 1.08 -2.53
      vertex -41.99 -15 -0.49
    endloop
  endfacet
  facet normal -0.2853 -0.3772 -0.8811
    outer loop
      vertex -13 -22 -7.5
      vertex -36.97 -28 2.83
      vertex -41.39 -23.91 2.51
    endloop
  endfacet
  facet normal 0.4152 -0.7342 0.5371
    outer loop
      vertex -13 -22 -7.5
      vertex -5.15 -18.27 -8.47
      vertex -36.97 -28 2.83
    endloop
  endfacet
  facet normal 0.4183 -0.4552 0.786
    outer loop
      vertex -5.15 -18.27 -8.47
      vertex -30.72 -25.14 1.16
      vertex -36.97 -28 2.83
    endloop
  endfacet
  facet normal -0.1769 -0.2854 -0.9419
    outer loop
      vertex -8.13 -16.34 -10.13
      vertex -13 -22 -7.5
      vertex -8 -2 -14.5
    endloop
  endfacet
  facet normal 0.1653 -0.2889 -0.943
    outer loop
      vertex -8.13 -16.34 -10.13
      vertex -8 -2 -14.5
      vertex -6.29 -6.31 -12.88
    endloop
  endfacet
  facet normal 0.7423 0.0431 -0.6687
    outer loop
      vertex -8 -2 -14.5
      vertex -5.81 5.58 -11.58
      vertex -6.29 -6.31 -12.88
    endloop
  endfacet
  facet normal -0.3077 -0.2449 -0.9194
    outer loop
      vertex -13 -22 -7.5
      vertex -41.39 -23.91 2.51
      vertex -8 -2 -14.5
    endloop
  endfacet
  facet normal 0.0373 -0.3166 -0.9478
    outer loop
      vertex -41.99 -15 -0.49
      vertex -26.96 0.3 -5.01
      vertex -41.39 -23.91 2.51
    endloop
  endfacet
  facet normal -0.4486 -0.0102 -0.8937
    outer loop
      vertex -41.39 -23.91 2.51
      vertex -26.96 0.3 -5.01
      vertex -8 -2 -14.5
    endloop
  endfacet
  facet normal -0.35 0.0678 -0.9343
    outer loop
      vertex -41.99 -15 -0.49
      vertex -33.43 1.08 -2.53
      vertex -26.96 0.3 -5.01
    endloop
  endfacet
  facet normal 0.2606 0.4105 0.8738
    outer loop
      vertex -31.07 -0.31 -1.57
      vertex -30.65 -6.92 1.41
      vertex -25.73 -6.85 -0.09
    endloop
  endfacet
  facet normal 0.0309 0.2886 0.9569
    outer loop
      vertex -15 -12 -1.5
      vertex -15.92 -6.53 -3.12
      vertex -23.72 5.48 -6.49
    endloop
  endfacet
  facet normal 0.2723 0.3187 0.9079
    outer loop
      vertex -15 -12 -1.5
      vertex -25.73 -6.85 -0.09
      vertex -30.65 -6.92 1.41
    endloop
  endfacet
  facet normal 0.2575 0.2835 0.9237
    outer loop
      vertex -15 -12 -1.5
      vertex -20.93 -6.55 -1.52
      vertex -25.73 -6.85 -0.09
    endloop
  endfacet
  facet normal 0.3901 0.4274 0.8156
    outer loop
      vertex -15 -12 -1.5
      vertex -23.72 5.48 -6.49
      vertex -20.93 -6.55 -1.52
    endloop
  endfacet
  facet normal 0.2333 0.4002 0.8862
    outer loop
      vertex -19.17 6.37 -8.09
      vertex -23.72 5.48 -6.49
      vertex -15.92 -6.53 -3.12
    endloop
  endfacet
  facet normal 0.2383 0.402 0.8841
    outer loop
      vertex -20.93 -6.55 -1.52
      vertex -25.96 3.49 -4.73
      vertex -25.73 -6.85 -0.09
    endloop
  endfacet
  facet normal -0.8281 0.2141 0.5182
    outer loop
      vertex -26.96 0.3 -5.01
      vertex -25.73 -6.85 -0.09
      vertex -25.96 3.49 -4.73
    endloop
  endfacet
  facet normal 0.1393 -0.5133 -0.8468
    outer loop
      vertex -13 -22 -7.5
      vertex -8.13 -16.34 -10.13
      vertex -5.15 -18.27 -8.47
    endloop
  endfacet
  facet normal 0.6004 0.0566 0.7977
    outer loop
      vertex -5.15 -18.27 -8.47
      vertex -5.37 -12.55 -8.71
      vertex -15 -12 -1.5
    endloop
  endfacet
  facet normal 0.4175 -0.2983 0.8583
    outer loop
      vertex -5.15 -18.27 -8.47
      vertex -15 -12 -1.5
      vertex -34.24 -17.49 5.95
    endloop
  endfacet
  facet normal 0.6004 0.0757 0.7961
    outer loop
      vertex -5.37 -12.55 -8.71
      vertex -11.38 -6.11 -4.79
      vertex -15 -12 -1.5
    endloop
  endfacet
  facet normal -0.4529 -0.0644 -0.8892
    outer loop
      vertex -8 -2 -14.5
      vertex -26.96 0.3 -5.01
      vertex -21.07 3.48 -8.24
    endloop
  endfacet
  facet normal 0.639 0.1354 0.7572
    outer loop
      vertex -5.37 -12.55 -8.71
      vertex -5.81 5.58 -11.58
      vertex -11.38 -6.11 -4.79
    endloop
  endfacet
  facet normal 0.3014 0.317 0.8992
    outer loop
      vertex -15 -12 -1.5
      vertex -11.38 -6.11 -4.79
      vertex -15.92 -6.53 -3.12
    endloop
  endfacet
  facet normal -0.5164 -0.6054 -0.6057
    outer loop
      vertex -36.97 -28 2.83
      vertex -53 -19 7.5
      vertex -41.39 -23.91 2.51
    endloop
  endfacet
  facet normal -0.5663 -0.0799 -0.8203
    outer loop
      vertex -41.99 -15 -0.49
      vertex -53 -19 7.5
      vertex -49.01 -12.37 4.1
    endloop
  endfacet
  facet normal -0.4827 -0.3085 -0.8196
    outer loop
      vertex -41.99 -15 -0.49
      vertex -41.39 -23.91 2.51
      vertex -53 -19 7.5
    endloop
  endfacet
  facet normal 0.1243 -0.3119 0.9419
    outer loop
      vertex -36.97 -28 2.83
      vertex -34.24 -17.49 5.95
      vertex -73 11 20.5
    endloop
  endfacet
  facet normal -0.5404 0.0254 -0.841
    outer loop
      vertex -41.99 -15 -0.49
      vertex -49.01 -12.37 4.1
      vertex -46.74 2.15 3.08
    endloop
  endfacet
  facet normal -0.2247 0.094 -0.9699
    outer loop
      vertex -51 -13 4.5
      vertex -53.93 3.31 6.76
      vertex -49.01 -12.37 4.1
    endloop
  endfacet
  facet normal -0.4545 0.0085 -0.8907
    outer loop
      vertex -49.01 -12.37 4.1
      vertex -53.93 3.31 6.76
      vertex -46.74 2.15 3.08
    endloop
  endfacet
  facet normal -0.4038 0.0779 -0.9115
    outer loop
      vertex -41.99 -15 -0.49
      vertex -46.74 2.15 3.08
      vertex -39.32 0.95 -0.31
    endloop
  endfacet
  facet normal -0.5948 -0.0534 -0.8021
    outer loop
      vertex -53 -19 7.5
      vertex -60.06 5.71 11.09
      vertex -49.01 -12.37 4.1
    endloop
  endfacet
  facet normal 0.2558 -0.2086 0.944
    outer loop
      vertex -51 -13 4.5
      vertex -49.01 -12.37 4.1
      vertex -60.06 5.71 11.09
    endloop
  endfacet
  facet normal 0.5141 0.3867 0.7656
    outer loop
      vertex -28.93 -15.48 4.28
      vertex -37.16 2.61 0.67
      vertex -73 11 20.5
    endloop
  endfacet
  facet normal 0.3174 -0.0518 0.9469
    outer loop
      vertex -28.93 -15.48 4.28
      vertex -73 11 20.5
      vertex -34.24 -17.49 5.95
    endloop
  endfacet
  facet normal -0.6022 -0.0563 -0.7964
    outer loop
      vertex -53 -19 7.5
      vertex -73 11 20.5
      vertex -60.06 5.71 11.09
    endloop
  endfacet
  facet normal 0.0715 -0.3561 0.9317
    outer loop
      vertex -36.97 -28 2.83
      vertex -73 11 20.5
      vertex -53 -19 7.5
    endloop
  endfacet
  facet normal 0.3891 -0.3536 0.8506
    outer loop
      vertex -36.97 -28 2.83
      vertex -30.72 -25.14 1.16
      vertex -34.24 -17.49 5.95
    endloop
  endfacet
  facet normal 0.4102 -0.3409 0.8459
    outer loop
      vertex -5.15 -18.27 -8.47
      vertex -34.24 -17.49 5.95
      vertex -30.72 -25.14 1.16
    endloop
  endfacet
  facet normal 0.4333 -0.5544 0.7105
    outer loop
      vertex -15 -12 -1.5
      vertex -28.93 -15.48 4.28
      vertex -34.24 -17.49 5.95
    endloop
  endfacet
  facet normal 0.2811 0.3554 0.8915
    outer loop
      vertex -15 -12 -1.5
      vertex -30.65 -6.92 1.41
      vertex -28.93 -15.48 4.28
    endloop
  endfacet
  facet normal 0.439 0.3637 0.8216
    outer loop
      vertex -28.93 -15.48 4.28
      vertex -30.65 -6.92 1.41
      vertex -37.16 2.61 0.67
    endloop
  endfacet
  facet normal -0.133 0.4003 0.9067
    outer loop
      vertex -31.07 -0.31 -1.57
      vertex -33.43 1.08 -2.53
      vertex -30.65 -6.92 1.41
    endloop
  endfacet
  facet normal -0.3464 -0.1412 -0.9274
    outer loop
      vertex -39.32 0.95 -0.31
      vertex -44.05 15.84 -0.81
      vertex -33.43 1.08 -2.53
    endloop
  endfacet
  facet normal -0.3205 0.272 -0.9073
    outer loop
      vertex -14.33 3.15 -10.72
      vertex -8 -2 -14.5
      vertex -21.07 3.48 -8.24
    endloop
  endfacet
  facet normal -0.2274 0.3789 -0.8971
    outer loop
      vertex -14.33 3.15 -10.72
      vertex -7.6 2.36 -12.76
      vertex -8 -2 -14.5
    endloop
  endfacet
  facet normal -0.065 0.375 -0.9247
    outer loop
      vertex -8 -2 -14.5
      vertex -7.6 2.36 -12.76
      vertex -5.81 5.58 -11.58
    endloop
  endfacet
  facet normal -0.1808 0.4254 -0.8868
    outer loop
      vertex -7.6 2.36 -12.76
      vertex -12.8 5.57 -10.16
      vertex -5.81 5.58 -11.58
    endloop
  endfacet
  facet normal -0.3673 0.2874 -0.8846
    outer loop
      vertex -21.07 3.48 -8.24
      vertex -23.72 5.48 -6.49
      vertex -19.17 6.37 -8.09
    endloop
  endfacet
  facet normal 0.7467 0.4841 0.4561
    outer loop
      vertex -44.05 15.84 -0.81
      vertex -30.65 -6.92 1.41
      vertex -33.43 1.08 -2.53
    endloop
  endfacet
  facet normal 0.2541 0.3924 0.884
    outer loop
      vertex -19.17 6.37 -8.09
      vertex -11.38 -6.11 -4.79
      vertex -5.81 5.58 -11.58
    endloop
  endfacet
  facet normal 0.2822 0.406 0.8692
    outer loop
      vertex -19.17 6.37 -8.09
      vertex -15.92 -6.53 -3.12
      vertex -11.38 -6.11 -4.79
    endloop
  endfacet
  facet normal -0.2463 0.3636 -0.8984
    outer loop
      vertex -19.17 6.37 -8.09
      vertex -12.8 5.57 -10.16
      vertex -14.33 3.15 -10.72
    endloop
  endfacet
  facet normal -0.146 0.6847 -0.714
    outer loop
      vertex -5.81 5.58 -11.58
      vertex -12.8 5.57 -10.16
      vertex -19.17 6.37 -8.09
    endloop
  endfacet
  facet normal -0.0402 -0.3492 0.9362
    outer loop
      vertex -51 -13 4.5
      vertex -60.06 5.71 11.09
      vertex -65.33 13.85 13.9
    endloop
  endfacet
  facet normal -0.5127 0.0268 -0.8582
    outer loop
      vertex -51 -13 4.5
      vertex -65.33 13.85 13.9
      vertex -53.93 3.31 6.76
    endloop
  endfacet
  facet normal -0.9197 -0.3705 0.1298
    outer loop
      vertex -53.93 3.31 6.76
      vertex -54.47 5.47 9.1
      vertex -58.36 15.06 8.91
    endloop
  endfacet
  facet normal -0.1699 -0.1523 0.9736
    outer loop
      vertex -46.74 2.15 3.08
      vertex -43.49 3.83 3.91
      vertex -51.37 15.05 4.29
    endloop
  endfacet
  facet normal -0.4236 -0.0673 -0.9033
    outer loop
      vertex -39.32 0.95 -0.31
      vertex -46.74 2.15 3.08
      vertex -51.37 15.05 4.29
    endloop
  endfacet
  facet normal 0.2016 0.212 0.9563
    outer loop
      vertex -44.05 15.84 -0.81
      vertex -37.16 2.61 0.67
      vertex -30.65 -6.92 1.41
    endloop
  endfacet
  facet normal -0.2191 0.6915 -0.6884
    outer loop
      vertex -37.16 2.61 0.67
      vertex -39.32 0.95 -0.31
      vertex -43.49 3.83 3.91
    endloop
  endfacet
  facet normal -0.3584 -0.0826 0.9299
    outer loop
      vertex -39.32 0.95 -0.31
      vertex -37.16 2.61 0.67
      vertex -44.05 15.84 -0.81
    endloop
  endfacet
  facet normal 0.7581 0.519 0.3949
    outer loop
      vertex -39.32 0.95 -0.31
      vertex -51.37 15.05 4.29
      vertex -43.49 3.83 3.91
    endloop
  endfacet
  facet normal -0.2045 0.7221 -0.6608
    outer loop
      vertex -43.49 3.83 3.91
      vertex -46.74 2.15 3.08
      vertex -54.47 5.47 9.1
    endloop
  endfacet
  facet normal -0.4568 -0.0095 -0.8895
    outer loop
      vertex -46.74 2.15 3.08
      vertex -53.93 3.31 6.76
      vertex -58.36 15.06 8.91
    endloop
  endfacet
  facet normal 0.662 0.2823 0.6943
    outer loop
      vertex -58.36 15.06 8.91
      vertex -54.47 5.47 9.1
      vertex -46.74 2.15 3.08
    endloop
  endfacet
  facet normal -0.2197 0.6905 -0.6892
    outer loop
      vertex -37.16 2.61 0.67
      vertex -43.49 3.83 3.91
      vertex -73 11 20.5
    endloop
  endfacet
  facet normal 0.3291 -0.1107 0.9378
    outer loop
      vertex -60.06 5.71 11.09
      vertex -54.47 5.47 9.1
      vertex -65.33 13.85 13.9
    endloop
  endfacet
  facet normal 0.2975 0.7348 -0.6096
    outer loop
      vertex -53.93 3.31 6.76
      vertex -65.33 13.85 13.9
      vertex -54.47 5.47 9.1
    endloop
  endfacet
  facet normal -0.2319 0.6723 -0.7031
    outer loop
      vertex -43.49 3.83 3.91
      vertex -54.47 5.47 9.1
      vertex -73 11 20.5
    endloop
  endfacet
  facet normal -0.2142 0.6957 -0.6857
    outer loop
      vertex -60.06 5.71 11.09
      vertex -73 11 20.5
      vertex -54.47 5.47 9.1
    endloop
  endfacet
  facet normal -0.3223 0.2592 -0.9105
    outer loop
      vertex -14.33 3.15 -10.72
      vertex -21.07 3.48 -8.24
      vertex -19.17 6.37 -8.09
    endloop
  endfacet
  facet normal -0.3727 -0.2524 -0.893
    outer loop
      vertex -33.43 1.08 -2.53
      vertex -31 8 -5.5
      vertex -26.96 0.3 -5.01
    endloop
  endfacet
  facet normal 0.7825 0.4387 0.4419
    outer loop
      vertex -26.96 0.3 -5.01
      vertex -31 8 -5.5
      vertex -25.73 -6.85 -0.09
    endloop
  endfacet
  facet normal 0.6191 0.4533 0.6412
    outer loop
      vertex -31 8 -5.5
      vertex -36 12 -3.5
      vertex -25.73 -6.85 -0.09
    endloop
  endfacet
  facet normal -0.3805 -0.0074 0.9247
    outer loop
      vertex -31.07 -0.31 -1.57
      vertex -36 12 -3.5
      vertex -33.43 1.08 -2.53
    endloop
  endfacet
  facet normal -0.1642 0.0883 0.9825
    outer loop
      vertex -31.07 -0.31 -1.57
      vertex -25.73 -6.85 -0.09
      vertex -36 12 -3.5
    endloop
  endfacet
  facet normal -0.4927 -0.1914 -0.8489
    outer loop
      vertex -33.43 1.08 -2.53
      vertex -36 12 -3.5
      vertex -31 8 -5.5
    endloop
  endfacet
  facet normal -0.2325 0.3564 -0.905
    outer loop
      vertex -7.6 2.36 -12.76
      vertex -14.33 3.15 -10.72
      vertex -12.8 5.57 -10.16
    endloop
  endfacet
  facet normal -0.4825 0.0746 0.8727
    outer loop
      vertex -26.96 0.3 -5.01
      vertex -25.96 3.49 -4.73
      vertex -28 11 -6.5
    endloop
  endfacet
  facet normal -0.4045 -0.1646 -0.8996
    outer loop
      vertex -26.96 0.3 -5.01
      vertex -28 11 -6.5
      vertex -21.07 3.48 -8.24
    endloop
  endfacet
  facet normal 0.7078 0.5496 0.4437
    outer loop
      vertex -21.07 3.48 -8.24
      vertex -28 11 -6.5
      vertex -23.72 5.48 -6.49
    endloop
  endfacet
  facet normal -0.3413 0.1268 0.9314
    outer loop
      vertex -20.93 -6.55 -1.52
      vertex -28 11 -6.5
      vertex -25.96 3.49 -4.73
    endloop
  endfacet
  facet normal 0.5463 0.4249 0.7218
    outer loop
      vertex -20.93 -6.55 -1.52
      vertex -23.72 5.48 -6.49
      vertex -28 11 -6.5
    endloop
  endfacet
endsolid kestrel
```

</details>

<details>
<summary><strong>Try an order match</strong> &nbsp; · &nbsp; Which orders fill first?</summary>

A limit buy for **120 shares at $101** hits this book. The engine uses price–time priority, and each fill trades at the resting order’s price.

| Ask | Shares | Arrival |
| ---: | ---: | :--- |
| $100 | 50 | First |
| $100 | 30 | Second |
| $101 | 70 | Third |
| $102 | 90 | Fourth |

<details>
<summary>Reveal the fills and the new best ask</summary>

The buyer takes the two **$100** asks in arrival order, then 40 shares at **$101**. The average fill price is **$100.33** per share, rounded to cents. The new best ask is **30 shares at $101**.

</details>
</details>

### [ToyDB](https://github.com/Aashcharya1/toydb-storage-engine) &nbsp; · &nbsp; Database internals

I implemented LRU and MRU buffer eviction, added slotted pages for variable-length records, and benchmarked how insertion order affects B+ tree construction and query I/O. [Browse the benchmarks](https://github.com/Aashcharya1/toydb-storage-engine/tree/main/results)

### [Loan Settlement Graph](https://github.com/Aashcharya1/Dynamic-Directed-Debt-Graph-for-Efficient-Settlement) &nbsp; · &nbsp; Graph optimization

I modeled debts as directed edges and used greedy settlement to reduce the number of payments. The visualizer lets you compare the graph before and after settlement. [Try the demo](https://debt-settlement-visualizer.vercel.app/) · [Visualizer source](https://github.com/Aashcharya1/debt-settlement-visualizer)

### [Chord](https://github.com/Aashcharya1/CHORD-Based-P2P-Network-Simulation) &nbsp; · &nbsp; Distributed systems

I used C++ and OMNeT++ to simulate peers splitting a job, routing subtasks through finger tables, and collecting the results. A gossip broadcast tells the network when the job is complete.

<details>
<summary><strong>Trace a lookup in 3D</strong> &nbsp; · &nbsp; Can you reach node 7 in three hops?</summary>

Each of the eight peers can move **1, 2 or 4 positions** forward around the ring. Node 0 is the endpoint of the tallest arc opposite the smaller arc. Follow the raised shortcuts, then the thick edge.

```stl
solid chord
  facet normal 0.3861 -0.7117 -0.5869
    outer loop
      vertex -34.41 -0.7 -8.19
      vertex -0.01 1 12.38
      vertex -0.24 -0.7 14.29
    endloop
  endfacet
  facet normal -0.3883 -0.7078 0.5902
    outer loop
      vertex -34.41 -0.7 -8.19
      vertex -0.24 -0.7 14.29
      vertex -0.89 -0.21 14.45
    endloop
  endfacet
  facet normal 0.3836 -0.7067 -0.5944
    outer loop
      vertex -34.4 -0.2 -8.78
      vertex -34.64 -0.12 -9.03
      vertex -33.15 1 -9.4
    endloop
  endfacet
  facet normal -0.3855 -0.7076 0.5922
    outer loop
      vertex -34.41 -0.7 -8.19
      vertex -35.61 1 -6.94
      vertex -35.46 -0.22 -8.3
    endloop
  endfacet
  facet normal 0.3876 -0.7085 -0.5898
    outer loop
      vertex -34.4 -0.2 -8.78
      vertex -33.15 1 -9.4
      vertex -0.01 1 12.38
    endloop
  endfacet
  facet normal 0.3888 -0.7061 -0.5918
    outer loop
      vertex -34.4 -0.2 -8.78
      vertex -0.01 1 12.38
      vertex -34.41 -0.7 -8.19
    endloop
  endfacet
  facet normal 0.3874 0.7091 -0.5891
    outer loop
      vertex -33.15 1 -9.4
      vertex -35.41 2.7 -8.84
      vertex -0.24 2.7 14.29
    endloop
  endfacet
  facet normal -0.3889 0.7065 0.5912
    outer loop
      vertex -0.89 2.21 14.45
      vertex -35.41 2.7 -8.84
      vertex -35.61 1 -6.94
    endloop
  endfacet
  facet normal -0.3881 -0.7079 0.5901
    outer loop
      vertex -34.41 -0.7 -8.19
      vertex -0.93 1 15.87
      vertex -35.61 1 -6.94
    endloop
  endfacet
  facet normal 0.3858 0.7117 -0.587
    outer loop
      vertex -33.15 1 -9.4
      vertex -0.24 2.7 14.29
      vertex -0.01 1 12.38
    endloop
  endfacet
  facet normal -0.3882 0.7077 0.5903
    outer loop
      vertex -35.41 2.7 -8.84
      vertex -0.89 2.21 14.45
      vertex -0.24 2.7 14.29
    endloop
  endfacet
  facet normal -0.3888 0.7066 0.5912
    outer loop
      vertex -0.93 1 15.87
      vertex -0.89 2.21 14.45
      vertex -35.61 1 -6.94
    endloop
  endfacet
  facet normal -0.3889 -0.7066 0.5911
    outer loop
      vertex -34.41 -0.7 -8.19
      vertex -0.89 -0.21 14.45
      vertex -0.93 1 15.87
    endloop
  endfacet
  facet normal -0.3919 -0.7057 0.5903
    outer loop
      vertex -0.93 1 15.87
      vertex -0.89 -0.21 14.45
      vertex -0.57 0.34 15.32
    endloop
  endfacet
  facet normal -0.3919 0.7057 0.5903
    outer loop
      vertex -0.93 1 15.87
      vertex -0.57 1.66 15.32
      vertex -0.89 2.21 14.45
    endloop
  endfacet
  facet normal 0.832 -0.0084 0.5547
    outer loop
      vertex -0.93 1 15.87
      vertex -0.57 0.34 15.32
      vertex -0.83 1 15.72
    endloop
  endfacet
  facet normal 0.832 0.0084 0.5547
    outer loop
      vertex -0.93 1 15.87
      vertex -0.83 1 15.72
      vertex -0.57 1.66 15.32
    endloop
  endfacet
  facet normal -0.5774 -0.5774 -0.5774
    outer loop
      vertex 32 1 -10.55
      vertex 38 1 -16.55
      vertex 36.52 -2.57 -11.5
    endloop
  endfacet
  facet normal -0.5774 -0.5774 -0.5774
    outer loop
      vertex 38 -5 -10.55
      vertex 36.52 -2.57 -11.5
      vertex 38 1 -16.55
    endloop
  endfacet
  facet normal 0.5774 -0.5774 -0.5774
    outer loop
      vertex 38 -5 -10.55
      vertex 38 1 -16.55
      vertex 44 1 -10.55
    endloop
  endfacet
  facet normal -0.5774 -0.5774 -0.5774
    outer loop
      vertex 32 1 -10.55
      vertex 36.52 -2.57 -11.5
      vertex 35.52 -2.52 -10.55
    endloop
  endfacet
  facet normal -0.5774 -0.5774 -0.5774
    outer loop
      vertex 38 -5 -10.55
      vertex 36.97 -3.97 -10.55
      vertex 36.52 -2.57 -11.5
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex 32 1 -10.55
      vertex 35.52 -2.52 -10.55
      vertex 35.41 -0.7 -8.84
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex 38 -5 -10.55
      vertex 35.41 -0.7 -8.84
      vertex 36.52 -2.57 -9.6
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex 38 -5 -10.55
      vertex 36.52 -2.57 -9.6
      vertex 36.97 -3.97 -10.55
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex 35.52 -2.52 -10.55
      vertex 36.52 -2.57 -9.6
      vertex 35.41 -0.7 -8.84
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex 38 -5 -10.55
      vertex 44 1 -10.55
      vertex 38 1 -4.55
    endloop
  endfacet
  facet normal -0.3874 -0.7091 -0.5891
    outer loop
      vertex 33.15 1 -9.4
      vertex 35.41 -0.7 -8.84
      vertex 0.24 -0.7 14.29
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex 38 -5 -10.55
      vertex 38 1 -4.55
      vertex 35.41 -0.7 -8.84
    endloop
  endfacet
  facet normal 0.3882 -0.7077 0.5903
    outer loop
      vertex 0.24 -0.7 14.29
      vertex 35.41 -0.7 -8.84
      vertex 0.89 -0.21 14.45
    endloop
  endfacet
  facet normal -0.27 -0.6511 -0.7093
    outer loop
      vertex 2.1 37.1 -10.55
      vertex 2.16 38.11 -11.5
      vertex 24.71 28.76 -11.5
    endloop
  endfacet
  facet normal 0.2705 0.6526 -0.7077
    outer loop
      vertex 2.16 38.11 -11.5
      vertex 3.56 38.56 -10.55
      vertex 24.77 29.77 -10.55
    endloop
  endfacet
  facet normal -0.2699 -0.6512 0.7093
    outer loop
      vertex 23.31 28.31 -10.55
      vertex 2.16 38.11 -9.6
      vertex 2.1 37.1 -10.55
    endloop
  endfacet
  facet normal 0.2706 0.6525 0.7078
    outer loop
      vertex 3.56 38.56 -10.55
      vertex 2.16 38.11 -9.6
      vertex 24.71 28.76 -9.6
    endloop
  endfacet
  facet normal -0.2705 -0.6526 -0.7077
    outer loop
      vertex 24.71 28.76 -11.5
      vertex 23.31 28.31 -10.55
      vertex 2.1 37.1 -10.55
    endloop
  endfacet
  facet normal 0.27 0.6511 -0.7093
    outer loop
      vertex 2.16 38.11 -11.5
      vertex 24.77 29.77 -10.55
      vertex 24.71 28.76 -11.5
    endloop
  endfacet
  facet normal -0.2706 -0.6525 0.7078
    outer loop
      vertex 2.16 38.11 -9.6
      vertex 23.31 28.31 -10.55
      vertex 24.71 28.76 -9.6
    endloop
  endfacet
  facet normal 0.2699 0.6512 0.7093
    outer loop
      vertex 3.56 38.56 -10.55
      vertex 24.71 28.76 -9.6
      vertex 24.77 29.77 -10.55
    endloop
  endfacet
  facet normal -0.6527 -0.2705 -0.7077
    outer loop
      vertex 27.31 24.31 -10.55
      vertex 27.76 25.71 -11.5
      vertex 36.52 4.57 -11.5
    endloop
  endfacet
  facet normal 0.6512 0.2697 -0.7094
    outer loop
      vertex 27.76 25.71 -11.5
      vertex 28.77 25.77 -10.55
      vertex 36.97 5.97 -10.55
    endloop
  endfacet
  facet normal -0.6524 -0.2707 0.7079
    outer loop
      vertex 27.31 24.31 -10.55
      vertex 35.52 4.52 -10.55
      vertex 27.76 25.71 -9.6
    endloop
  endfacet
  facet normal 0.6512 0.2698 0.7093
    outer loop
      vertex 27.76 25.71 -9.6
      vertex 36.52 4.57 -9.6
      vertex 28.77 25.77 -10.55
    endloop
  endfacet
  facet normal -0.5774 0.5774 -0.5774
    outer loop
      vertex 32 1 -10.55
      vertex 36.52 4.57 -11.5
      vertex 38 1 -16.55
    endloop
  endfacet
  facet normal -0.5774 0.5774 -0.5774
    outer loop
      vertex 38 1 -16.55
      vertex 36.52 4.57 -11.5
      vertex 38 7 -10.55
    endloop
  endfacet
  facet normal 0.5774 0.5774 -0.5774
    outer loop
      vertex 38 1 -16.55
      vertex 38 7 -10.55
      vertex 44 1 -10.55
    endloop
  endfacet
  facet normal -0.5774 0.5774 -0.5774
    outer loop
      vertex 32 1 -10.55
      vertex 35.52 4.52 -10.55
      vertex 36.52 4.57 -11.5
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex 32 1 -10.55
      vertex 35.41 -0.7 -8.84
      vertex 33.15 1 -9.4
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex 32 1 -10.55
      vertex 33.15 1 -9.4
      vertex 35.41 2.7 -8.84
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex 32 1 -10.55
      vertex 35.41 2.7 -8.84
      vertex 35.52 4.52 -10.55
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex 35.52 4.52 -10.55
      vertex 35.41 2.7 -8.84
      vertex 36.52 4.57 -9.6
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex 36.52 4.57 -9.6
      vertex 35.41 2.7 -8.84
      vertex 35.61 1 -6.94
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex 38 7 -10.55
      vertex 36.52 4.57 -9.6
      vertex 35.61 1 -6.94
    endloop
  endfacet
  facet normal -0.5774 0.5774 -0.5774
    outer loop
      vertex 38 7 -10.55
      vertex 36.52 4.57 -11.5
      vertex 36.97 5.97 -10.55
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex 38 7 -10.55
      vertex 36.97 5.97 -10.55
      vertex 36.52 4.57 -9.6
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex 38 7 -10.55
      vertex 38 1 -4.55
      vertex 44 1 -10.55
    endloop
  endfacet
  facet normal -0.6556 -0.272 -0.7044
    outer loop
      vertex 35.52 4.52 -10.55
      vertex 27.31 24.31 -10.55
      vertex 36.52 4.57 -11.5
    endloop
  endfacet
  facet normal 0.6527 0.2705 -0.7077
    outer loop
      vertex 36.97 5.97 -10.55
      vertex 36.52 4.57 -11.5
      vertex 27.76 25.71 -11.5
    endloop
  endfacet
  facet normal -0.6557 -0.2717 0.7045
    outer loop
      vertex 35.52 4.52 -10.55
      vertex 36.52 4.57 -9.6
      vertex 27.76 25.71 -9.6
    endloop
  endfacet
  facet normal 0.6528 0.2704 0.7076
    outer loop
      vertex 28.77 25.77 -10.55
      vertex 36.52 4.57 -9.6
      vertex 36.97 5.97 -10.55
    endloop
  endfacet
  facet normal -0.3872 0.7089 -0.5895
    outer loop
      vertex -0.01 1 12.38
      vertex 35.41 2.7 -8.84
      vertex 33.15 1 -9.4
    endloop
  endfacet
  facet normal 0.3889 -0.7065 0.5912
    outer loop
      vertex 0.89 -0.21 14.45
      vertex 35.41 -0.7 -8.84
      vertex 35.61 1 -6.94
    endloop
  endfacet
  facet normal 0.3889 0.7065 0.5912
    outer loop
      vertex 0.89 2.21 14.45
      vertex 35.61 1 -6.94
      vertex 35.41 2.7 -8.84
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex 38 1 -4.55
      vertex 35.61 1 -6.94
      vertex 35.41 -0.7 -8.84
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex 38 7 -10.55
      vertex 35.61 1 -6.94
      vertex 38 1 -4.55
    endloop
  endfacet
  facet normal -0.3844 -0.714 -0.5852
    outer loop
      vertex 33.15 1 -9.4
      vertex 0.24 -0.7 14.29
      vertex -0.01 1 12.38
    endloop
  endfacet
  facet normal -0.3848 0.7139 -0.5851
    outer loop
      vertex 35.41 2.7 -8.84
      vertex -0.01 1 12.38
      vertex 0.24 2.7 14.29
    endloop
  endfacet
  facet normal 0.3882 0.7077 0.5903
    outer loop
      vertex 0.89 2.21 14.45
      vertex 35.41 2.7 -8.84
      vertex 0.24 2.7 14.29
    endloop
  endfacet
  facet normal 0.3888 -0.7066 0.5912
    outer loop
      vertex 0.93 1 15.87
      vertex 0.89 -0.21 14.45
      vertex 35.61 1 -6.94
    endloop
  endfacet
  facet normal 0.3888 0.7066 0.5912
    outer loop
      vertex 0.93 1 15.87
      vertex 35.61 1 -6.94
      vertex 0.89 2.21 14.45
    endloop
  endfacet
  facet normal 0.3919 -0.7057 0.5903
    outer loop
      vertex 0.93 1 15.87
      vertex 0.57 0.34 15.32
      vertex 0.89 -0.21 14.45
    endloop
  endfacet
  facet normal 0.3919 0.7057 0.5903
    outer loop
      vertex 0.93 1 15.87
      vertex 0.89 2.21 14.45
      vertex 0.57 1.66 15.32
    endloop
  endfacet
  facet normal -0.832 -0.0084 0.5547
    outer loop
      vertex 0.93 1 15.87
      vertex 0.83 1 15.72
      vertex 0.57 0.34 15.32
    endloop
  endfacet
  facet normal -0.832 0.0084 0.5547
    outer loop
      vertex 0.93 1 15.87
      vertex 0.57 1.66 15.32
      vertex 0.83 1 15.72
    endloop
  endfacet
  facet normal -0.5774 -0.5774 -0.5774
    outer loop
      vertex 26.87 27.87 -14.55
      vertex 26.87 23.87 -10.55
      vertex 22.87 27.87 -10.55
    endloop
  endfacet
  facet normal 0.5774 -0.5774 -0.5774
    outer loop
      vertex 26.87 27.87 -14.55
      vertex 27.76 25.71 -11.5
      vertex 26.87 23.87 -10.55
    endloop
  endfacet
  facet normal 0.5774 -0.5774 -0.5774
    outer loop
      vertex 26.87 23.87 -10.55
      vertex 27.76 25.71 -11.5
      vertex 27.31 24.31 -10.55
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex 26.87 23.87 -10.55
      vertex 27.31 24.31 -10.55
      vertex 27.76 25.71 -9.6
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex 26.87 23.87 -10.55
      vertex 26.87 27.87 -6.55
      vertex 22.87 27.87 -10.55
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex 26.87 23.87 -10.55
      vertex 27.76 25.71 -9.6
      vertex 26.87 27.87 -6.55
    endloop
  endfacet
  facet normal -0.5774 0.5774 -0.5774
    outer loop
      vertex 22.87 27.87 -10.55
      vertex 23.31 28.31 -10.55
      vertex 24.71 28.76 -11.5
    endloop
  endfacet
  facet normal -0.5774 0.5774 -0.5774
    outer loop
      vertex 26.87 27.87 -14.55
      vertex 22.87 27.87 -10.55
      vertex 24.71 28.76 -11.5
    endloop
  endfacet
  facet normal -0.5774 0.5774 -0.5774
    outer loop
      vertex 26.87 27.87 -14.55
      vertex 24.71 28.76 -11.5
      vertex 26.87 31.87 -10.55
    endloop
  endfacet
  facet normal -0.5774 0.5774 -0.5774
    outer loop
      vertex 26.87 31.87 -10.55
      vertex 24.71 28.76 -11.5
      vertex 24.77 29.77 -10.55
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex 22.87 27.87 -10.55
      vertex 24.71 28.76 -9.6
      vertex 23.31 28.31 -10.55
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex 22.87 27.87 -10.55
      vertex 26.87 27.87 -6.55
      vertex 24.71 28.76 -9.6
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex 26.87 31.87 -10.55
      vertex 24.71 28.76 -9.6
      vertex 26.87 27.87 -6.55
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex 26.87 31.87 -10.55
      vertex 24.77 29.77 -10.55
      vertex 24.71 28.76 -9.6
    endloop
  endfacet
  facet normal 0.5774 -0.5774 -0.5774
    outer loop
      vertex 30.87 27.87 -10.55
      vertex 28.77 25.77 -10.55
      vertex 27.76 25.71 -11.5
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex 30.87 27.87 -10.55
      vertex 27.76 25.71 -9.6
      vertex 28.77 25.77 -10.55
    endloop
  endfacet
  facet normal 0.5774 -0.5774 -0.5774
    outer loop
      vertex 26.87 27.87 -14.55
      vertex 30.87 27.87 -10.55
      vertex 27.76 25.71 -11.5
    endloop
  endfacet
  facet normal 0.5774 0.5774 -0.5774
    outer loop
      vertex 26.87 27.87 -14.55
      vertex 26.87 31.87 -10.55
      vertex 30.87 27.87 -10.55
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex 30.87 27.87 -10.55
      vertex 26.87 27.87 -6.55
      vertex 27.76 25.71 -9.6
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex 26.87 31.87 -10.55
      vertex 26.87 27.87 -6.55
      vertex 30.87 27.87 -10.55
    endloop
  endfacet
  facet normal -0.5774 -0.5774 -0.5774
    outer loop
      vertex 0 39 -14.55
      vertex 0 35 -10.55
      vertex -2.16 38.11 -11.5
    endloop
  endfacet
  facet normal -0.5774 -0.5774 -0.5774
    outer loop
      vertex 0 35 -10.55
      vertex -2.1 37.1 -10.55
      vertex -2.16 38.11 -11.5
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex 0 35 -10.55
      vertex 0 39 -6.55
      vertex -2.1 37.1 -10.55
    endloop
  endfacet
  facet normal -0.5774 -0.5774 -0.5774
    outer loop
      vertex -4 39 -10.55
      vertex -2.16 38.11 -11.5
      vertex -3.56 38.56 -10.55
    endloop
  endfacet
  facet normal -0.5774 -0.5774 -0.5774
    outer loop
      vertex -4 39 -10.55
      vertex 0 39 -14.55
      vertex -2.16 38.11 -11.5
    endloop
  endfacet
  facet normal -0.5774 0.5774 -0.5774
    outer loop
      vertex -4 39 -10.55
      vertex 0 43 -10.55
      vertex 0 39 -14.55
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex -4 39 -10.55
      vertex -3.56 38.56 -10.55
      vertex -2.16 38.11 -9.6
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex 0 39 -6.55
      vertex -2.16 38.11 -9.6
      vertex -2.1 37.1 -10.55
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex -4 39 -10.55
      vertex -2.16 38.11 -9.6
      vertex 0 39 -6.55
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex -4 39 -10.55
      vertex 0 39 -6.55
      vertex 0 43 -10.55
    endloop
  endfacet
  facet normal 0.5774 -0.5774 -0.5774
    outer loop
      vertex 0 39 -14.55
      vertex 2.16 38.11 -11.5
      vertex 0 35 -10.55
    endloop
  endfacet
  facet normal 0.5774 -0.5774 -0.5774
    outer loop
      vertex 0 35 -10.55
      vertex 2.16 38.11 -11.5
      vertex 2.1 37.1 -10.55
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex 0 35 -10.55
      vertex 2.1 37.1 -10.55
      vertex 2.16 38.11 -9.6
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex 0 35 -10.55
      vertex 2.16 38.11 -9.6
      vertex 0 39 -6.55
    endloop
  endfacet
  facet normal 0.5774 -0.5774 -0.5774
    outer loop
      vertex 0 39 -14.55
      vertex 4 39 -10.55
      vertex 2.16 38.11 -11.5
    endloop
  endfacet
  facet normal 0.5774 0.5774 -0.5774
    outer loop
      vertex 0 39 -14.55
      vertex 0 43 -10.55
      vertex 4 39 -10.55
    endloop
  endfacet
  facet normal 0.5774 -0.5774 -0.5774
    outer loop
      vertex 4 39 -10.55
      vertex 3.56 38.56 -10.55
      vertex 2.16 38.11 -11.5
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex 4 39 -10.55
      vertex 0 39 -6.55
      vertex 2.16 38.11 -9.6
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex 0 43 -10.55
      vertex 0 39 -6.55
      vertex 4 39 -10.55
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex 4 39 -10.55
      vertex 2.16 38.11 -9.6
      vertex 3.56 38.56 -10.55
    endloop
  endfacet
  facet normal -0.5774 -0.5774 -0.5774
    outer loop
      vertex -30.87 27.87 -10.55
      vertex -27.76 25.71 -11.5
      vertex -28.77 25.77 -10.55
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex -26.87 27.87 -6.55
      vertex -28.77 25.77 -10.55
      vertex -27.76 25.71 -9.6
    endloop
  endfacet
  facet normal -0.5774 -0.5774 -0.5774
    outer loop
      vertex -26.87 27.87 -14.55
      vertex -27.76 25.71 -11.5
      vertex -30.87 27.87 -10.55
    endloop
  endfacet
  facet normal -0.5774 0.5774 -0.5774
    outer loop
      vertex -26.87 27.87 -14.55
      vertex -30.87 27.87 -10.55
      vertex -26.87 31.87 -10.55
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex -30.87 27.87 -10.55
      vertex -28.77 25.77 -10.55
      vertex -26.87 27.87 -6.55
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex -30.87 27.87 -10.55
      vertex -26.87 27.87 -6.55
      vertex -26.87 31.87 -10.55
    endloop
  endfacet
  facet normal -0.5774 -0.5774 -0.5774
    outer loop
      vertex -26.87 27.87 -14.55
      vertex -26.87 23.87 -10.55
      vertex -27.76 25.71 -11.5
    endloop
  endfacet
  facet normal 0.5774 -0.5774 -0.5774
    outer loop
      vertex -26.87 27.87 -14.55
      vertex -22.87 27.87 -10.55
      vertex -26.87 23.87 -10.55
    endloop
  endfacet
  facet normal -0.5774 -0.5774 -0.5774
    outer loop
      vertex -26.87 23.87 -10.55
      vertex -27.31 24.31 -10.55
      vertex -27.76 25.71 -11.5
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex -26.87 23.87 -10.55
      vertex -27.76 25.71 -9.6
      vertex -27.31 24.31 -10.55
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex -26.87 23.87 -10.55
      vertex -26.87 27.87 -6.55
      vertex -27.76 25.71 -9.6
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex -26.87 23.87 -10.55
      vertex -22.87 27.87 -10.55
      vertex -26.87 27.87 -6.55
    endloop
  endfacet
  facet normal 0.5774 0.5774 -0.5774
    outer loop
      vertex -26.87 27.87 -14.55
      vertex -26.87 31.87 -10.55
      vertex -24.71 28.76 -11.5
    endloop
  endfacet
  facet normal 0.5774 0.5774 -0.5774
    outer loop
      vertex -26.87 27.87 -14.55
      vertex -24.71 28.76 -11.5
      vertex -22.87 27.87 -10.55
    endloop
  endfacet
  facet normal 0.5774 0.5774 -0.5774
    outer loop
      vertex -26.87 31.87 -10.55
      vertex -24.77 29.77 -10.55
      vertex -24.71 28.76 -11.5
    endloop
  endfacet
  facet normal 0.5774 0.5774 -0.5774
    outer loop
      vertex -22.87 27.87 -10.55
      vertex -24.71 28.76 -11.5
      vertex -23.31 28.31 -10.55
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex -26.87 31.87 -10.55
      vertex -26.87 27.87 -6.55
      vertex -24.71 28.76 -9.6
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex -22.87 27.87 -10.55
      vertex -24.71 28.76 -9.6
      vertex -26.87 27.87 -6.55
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex -26.87 31.87 -10.55
      vertex -24.71 28.76 -9.6
      vertex -24.77 29.77 -10.55
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex -22.87 27.87 -10.55
      vertex -23.31 28.31 -10.55
      vertex -24.71 28.76 -9.6
    endloop
  endfacet
  facet normal -0.5774 -0.5774 -0.5774
    outer loop
      vertex -38 -5 -10.55
      vertex -44 1 -10.55
      vertex -38 1 -16.55
    endloop
  endfacet
  facet normal 0.5774 -0.5774 -0.5774
    outer loop
      vertex -38 -5 -10.55
      vertex -38 1 -16.55
      vertex -36.52 -2.57 -11.5
    endloop
  endfacet
  facet normal 0.5774 -0.5774 -0.5774
    outer loop
      vertex -38 1 -16.55
      vertex -32 1 -10.55
      vertex -36.52 -2.57 -11.5
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex -38 -5 -10.55
      vertex -38 1 -4.55
      vertex -44 1 -10.55
    endloop
  endfacet
  facet normal 0.5774 -0.5774 -0.5774
    outer loop
      vertex -38 -5 -10.55
      vertex -36.52 -2.57 -11.5
      vertex -36.97 -3.97 -10.55
    endloop
  endfacet
  facet normal 0.5774 -0.5774 -0.5774
    outer loop
      vertex -32 1 -10.55
      vertex -35.52 -2.52 -10.55
      vertex -36.52 -2.57 -11.5
    endloop
  endfacet
  facet normal 0.5682 -0.5682 0.5952
    outer loop
      vertex -32 1 -10.55
      vertex -35.11 -1.89 -10.34
      vertex -35.52 -2.52 -10.55
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex -38 -5 -10.55
      vertex -36.97 -3.97 -10.55
      vertex -36.52 -2.57 -9.6
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex -38 -5 -10.55
      vertex -36.52 -2.57 -9.6
      vertex -37.01 -2.39 -8.93
    endloop
  endfacet
  facet normal 0.5807 -0.5713 0.58
    outer loop
      vertex -35.52 -2.52 -10.55
      vertex -35.11 -1.89 -10.34
      vertex -37.01 -2.39 -8.93
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex -36.52 -2.57 -9.6
      vertex -35.52 -2.52 -10.55
      vertex -37.01 -2.39 -8.93
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex -38 -5 -10.55
      vertex -37.01 -2.39 -8.93
      vertex -36.51 -0.49 -7.53
    endloop
  endfacet
  facet normal 0.578 -0.579 0.575
    outer loop
      vertex -34.64 -0.12 -9.03
      vertex -35.11 -1.89 -10.34
      vertex -33.15 1 -9.4
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex -38 -5 -10.55
      vertex -36.51 -0.49 -7.53
      vertex -38 1 -4.55
    endloop
  endfacet
  facet normal -0.5774 0.5774 -0.5774
    outer loop
      vertex -38 1 -16.55
      vertex -44 1 -10.55
      vertex -38 7 -10.55
    endloop
  endfacet
  facet normal 0.5774 0.5774 -0.5774
    outer loop
      vertex -38 1 -16.55
      vertex -38 7 -10.55
      vertex -36.52 4.57 -11.5
    endloop
  endfacet
  facet normal 0.5774 0.5774 -0.5774
    outer loop
      vertex -38 1 -16.55
      vertex -36.52 4.57 -11.5
      vertex -32 1 -10.55
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex -44 1 -10.55
      vertex -38 1 -4.55
      vertex -38 7 -10.55
    endloop
  endfacet
  facet normal 0.5774 0.5774 -0.5774
    outer loop
      vertex -32 1 -10.55
      vertex -36.52 4.57 -11.5
      vertex -35.52 4.52 -10.55
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex -35.52 4.52 -10.55
      vertex -36.52 4.57 -9.6
      vertex -35.41 2.7 -8.84
    endloop
  endfacet
  facet normal 0.5767 -0.5787 0.5767
    outer loop
      vertex -32 1 -10.55
      vertex -33.15 1 -9.4
      vertex -35.11 -1.89 -10.34
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex -32 1 -10.55
      vertex -35.41 2.7 -8.84
      vertex -33.15 1 -9.4
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex -32 1 -10.55
      vertex -35.52 4.52 -10.55
      vertex -35.41 2.7 -8.84
    endloop
  endfacet
  facet normal 0.5774 0.5774 -0.5774
    outer loop
      vertex -38 7 -10.55
      vertex -36.97 5.97 -10.55
      vertex -36.52 4.57 -11.5
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex -38 7 -10.55
      vertex -36.52 4.57 -9.6
      vertex -36.97 5.97 -10.55
    endloop
  endfacet
  facet normal 0.5743 -0.5769 0.5808
    outer loop
      vertex -36.51 -0.49 -7.53
      vertex -35.46 -0.22 -8.3
      vertex -35.61 1 -6.94
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex -38 1 -4.55
      vertex -36.51 -0.49 -7.53
      vertex -35.61 1 -6.94
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex -38 1 -4.55
      vertex -35.61 1 -6.94
      vertex -35.41 2.7 -8.84
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex -38 7 -10.55
      vertex -38 1 -4.55
      vertex -36.52 4.57 -9.6
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex -38 1 -4.55
      vertex -35.41 2.7 -8.84
      vertex -36.52 4.57 -9.6
    endloop
  endfacet
  facet normal -0.5774 -0.5774 -0.5774
    outer loop
      vertex -26.87 -25.87 -14.55
      vertex -26.87 -29.87 -10.55
      vertex -30.87 -25.87 -10.55
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex -30.87 -25.87 -10.55
      vertex -26.87 -29.87 -10.55
      vertex -26.87 -25.87 -6.55
    endloop
  endfacet
  facet normal -0.5774 0.5774 -0.5774
    outer loop
      vertex -26.87 -25.87 -14.55
      vertex -30.87 -25.87 -10.55
      vertex -27.76 -23.71 -11.5
    endloop
  endfacet
  facet normal -0.5774 0.5774 -0.5774
    outer loop
      vertex -30.87 -25.87 -10.55
      vertex -28.77 -23.77 -10.55
      vertex -27.76 -23.71 -11.5
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex -30.87 -25.87 -10.55
      vertex -27.76 -23.71 -9.6
      vertex -28.77 -23.77 -10.55
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex -30.87 -25.87 -10.55
      vertex -26.87 -25.87 -6.55
      vertex -27.76 -23.71 -9.6
    endloop
  endfacet
  facet normal 0.5774 -0.5774 -0.5774
    outer loop
      vertex -26.87 -25.87 -14.55
      vertex -24.71 -26.76 -11.5
      vertex -26.87 -29.87 -10.55
    endloop
  endfacet
  facet normal 0.5774 -0.5774 -0.5774
    outer loop
      vertex -26.87 -29.87 -10.55
      vertex -24.71 -26.76 -11.5
      vertex -24.77 -27.77 -10.55
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex -26.87 -29.87 -10.55
      vertex -24.77 -27.77 -10.55
      vertex -24.71 -26.76 -9.6
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex -26.87 -29.87 -10.55
      vertex -24.71 -26.76 -9.6
      vertex -26.87 -25.87 -6.55
    endloop
  endfacet
  facet normal 0.5774 -0.5774 -0.5774
    outer loop
      vertex -26.87 -25.87 -14.55
      vertex -22.87 -25.87 -10.55
      vertex -24.71 -26.76 -11.5
    endloop
  endfacet
  facet normal 0.5774 0.5774 -0.5774
    outer loop
      vertex -26.87 -25.87 -14.55
      vertex -26.87 -21.87 -10.55
      vertex -22.87 -25.87 -10.55
    endloop
  endfacet
  facet normal -0.5774 0.5774 -0.5774
    outer loop
      vertex -26.87 -25.87 -14.55
      vertex -27.76 -23.71 -11.5
      vertex -26.87 -21.87 -10.55
    endloop
  endfacet
  facet normal -0.5774 0.5774 -0.5774
    outer loop
      vertex -26.87 -21.87 -10.55
      vertex -27.76 -23.71 -11.5
      vertex -27.31 -22.31 -10.55
    endloop
  endfacet
  facet normal 0.5774 -0.5774 -0.5774
    outer loop
      vertex -22.87 -25.87 -10.55
      vertex -23.31 -26.31 -10.55
      vertex -24.71 -26.76 -11.5
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex -22.87 -25.87 -10.55
      vertex -26.87 -25.87 -6.55
      vertex -24.71 -26.76 -9.6
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex -26.87 -21.87 -10.55
      vertex -26.87 -25.87 -6.55
      vertex -22.87 -25.87 -10.55
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex -26.87 -21.87 -10.55
      vertex -27.31 -22.31 -10.55
      vertex -27.76 -23.71 -9.6
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex -26.87 -21.87 -10.55
      vertex -27.76 -23.71 -9.6
      vertex -26.87 -25.87 -6.55
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex -22.87 -25.87 -10.55
      vertex -24.71 -26.76 -9.6
      vertex -23.31 -26.31 -10.55
    endloop
  endfacet
  facet normal -0.5774 -0.5774 -0.5774
    outer loop
      vertex 0 -37 -16.55
      vertex 0 -43 -10.55
      vertex -6 -37 -10.55
    endloop
  endfacet
  facet normal -0.5774 0.5774 -0.5774
    outer loop
      vertex 0 -37 -16.55
      vertex -6 -37 -10.55
      vertex -3.57 -35.52 -11.5
    endloop
  endfacet
  facet normal -0.5774 0.5774 -0.5774
    outer loop
      vertex 0 -37 -16.55
      vertex -3.57 -35.52 -11.5
      vertex 0 -31 -10.55
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex -6 -37 -10.55
      vertex 0 -43 -10.55
      vertex 0 -37 -4.55
    endloop
  endfacet
  facet normal -0.5774 0.5774 -0.5774
    outer loop
      vertex -6 -37 -10.55
      vertex -4.97 -35.97 -10.55
      vertex -3.57 -35.52 -11.5
    endloop
  endfacet
  facet normal -0.5774 0.5774 -0.5774
    outer loop
      vertex 0 -31 -10.55
      vertex -3.57 -35.52 -11.5
      vertex -3.52 -34.52 -10.55
    endloop
  endfacet
  facet normal -0.5682 0.5682 0.5952
    outer loop
      vertex 0 -31 -10.55
      vertex -3.52 -34.52 -10.55
      vertex -2.89 -34.11 -10.34
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex -6 -37 -10.55
      vertex -3.39 -36.01 -8.93
      vertex -4.97 -35.97 -10.55
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex -4.97 -35.97 -10.55
      vertex -3.39 -36.01 -8.93
      vertex -3.57 -35.52 -9.6
    endloop
  endfacet
  facet normal -0.5735 0.5801 0.5784
    outer loop
      vertex -3.57 -35.52 -9.6
      vertex -3.39 -36.01 -8.93
      vertex -2.89 -34.11 -10.34
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex -6 -37 -10.55
      vertex -1.49 -35.51 -7.53
      vertex -3.39 -36.01 -8.93
    endloop
  endfacet
  facet normal -0.5711 0.5802 0.5807
    outer loop
      vertex -3.52 -34.52 -10.55
      vertex -3.57 -35.52 -9.6
      vertex -2.89 -34.11 -10.34
    endloop
  endfacet
  facet normal -0.5792 0.5771 0.5758
    outer loop
      vertex 0 -31 -10.55
      vertex -2.89 -34.11 -10.34
      vertex -0.99 -33.61 -8.93
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex 0 -31 -10.55
      vertex -0.99 -33.61 -8.93
      vertex -1.49 -35.51 -7.53
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex -6 -37 -10.55
      vertex 0 -37 -4.55
      vertex -1.49 -35.51 -7.53
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex 0 -31 -10.55
      vertex -1.49 -35.51 -7.53
      vertex 0 -37 -4.55
    endloop
  endfacet
  facet normal 0.5774 -0.5774 -0.5774
    outer loop
      vertex 0 -37 -16.55
      vertex 6 -37 -10.55
      vertex 0 -43 -10.55
    endloop
  endfacet
  facet normal 0.5774 0.5774 -0.5774
    outer loop
      vertex 0 -37 -16.55
      vertex 0 -31 -10.55
      vertex 2.83 -35.83 -12.55
    endloop
  endfacet
  facet normal 0.5774 0.5774 -0.5774
    outer loop
      vertex 0 -37 -16.55
      vertex 2.83 -35.83 -12.55
      vertex 6 -37 -10.55
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex 0 -43 -10.55
      vertex 6 -37 -10.55
      vertex 0 -37 -4.55
    endloop
  endfacet
  facet normal 0.5774 0.5774 -0.5774
    outer loop
      vertex 0 -31 -10.55
      vertex 2.71 -33.71 -10.55
      vertex 2.83 -35.83 -12.55
    endloop
  endfacet
  facet normal 0.5774 0.5774 -0.5774
    outer loop
      vertex 6 -37 -10.55
      vertex 2.83 -35.83 -12.55
      vertex 5.77 -36.77 -10.55
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex 0 -31 -10.55
      vertex 0 -37 -4.55
      vertex 2.71 -33.71 -10.55
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex 6 -37 -10.55
      vertex 5.77 -36.77 -10.55
      vertex 2.83 -35.83 -8.55
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex 0 -37 -4.55
      vertex 2.83 -35.83 -8.55
      vertex 2.71 -33.71 -10.55
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex 0 -37 -4.55
      vertex 6 -37 -10.55
      vertex 2.83 -35.83 -8.55
    endloop
  endfacet
  facet normal -0.5774 -0.5774 -0.5774
    outer loop
      vertex 26.87 -25.87 -16.55
      vertex 26.87 -31.87 -10.55
      vertex 24.04 -27.04 -12.55
    endloop
  endfacet
  facet normal -0.5774 -0.5774 -0.5774
    outer loop
      vertex 20.87 -25.87 -10.55
      vertex 26.87 -25.87 -16.55
      vertex 24.04 -27.04 -12.55
    endloop
  endfacet
  facet normal -0.5774 0.5774 -0.5774
    outer loop
      vertex 20.87 -25.87 -10.55
      vertex 26.87 -19.87 -10.55
      vertex 26.87 -25.87 -16.55
    endloop
  endfacet
  facet normal 0.5774 0.5774 -0.5774
    outer loop
      vertex 26.87 -25.87 -16.55
      vertex 26.87 -19.87 -10.55
      vertex 28.35 -22.3 -11.5
    endloop
  endfacet
  facet normal 0.5774 -0.5774 -0.5774
    outer loop
      vertex 26.87 -25.87 -16.55
      vertex 32.87 -25.87 -10.55
      vertex 26.87 -31.87 -10.55
    endloop
  endfacet
  facet normal 0.5774 0.5774 -0.5774
    outer loop
      vertex 26.87 -25.87 -16.55
      vertex 28.35 -22.3 -11.5
      vertex 32.87 -25.87 -10.55
    endloop
  endfacet
  facet normal -0.5774 -0.5774 -0.5774
    outer loop
      vertex 26.87 -31.87 -10.55
      vertex 24.16 -29.16 -10.55
      vertex 24.04 -27.04 -12.55
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex 26.87 -31.87 -10.55
      vertex 26.87 -25.87 -4.55
      vertex 24.16 -29.16 -10.55
    endloop
  endfacet
  facet normal -0.5774 -0.5774 -0.5774
    outer loop
      vertex 20.87 -25.87 -10.55
      vertex 24.04 -27.04 -12.55
      vertex 21.1 -26.1 -10.55
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex 20.87 -25.87 -10.55
      vertex 21.1 -26.1 -10.55
      vertex 24.04 -27.04 -8.55
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex 20.87 -25.87 -10.55
      vertex 26.87 -25.87 -4.55
      vertex 26.87 -19.87 -10.55
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex 26.87 -31.87 -10.55
      vertex 32.87 -25.87 -10.55
      vertex 26.87 -25.87 -4.55
    endloop
  endfacet
  facet normal 0.5774 0.5774 -0.5774
    outer loop
      vertex 32.87 -25.87 -10.55
      vertex 28.35 -22.3 -11.5
      vertex 29.35 -22.35 -10.55
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex 32.87 -25.87 -10.55
      vertex 29.35 -22.35 -10.55
      vertex 28.35 -22.3 -9.6
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex 26.87 -25.87 -4.55
      vertex 24.04 -27.04 -8.55
      vertex 24.16 -29.16 -10.55
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex 20.87 -25.87 -10.55
      vertex 24.04 -27.04 -8.55
      vertex 26.87 -25.87 -4.55
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex 26.87 -25.87 -4.55
      vertex 28.35 -22.3 -9.6
      vertex 26.87 -19.87 -10.55
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex 32.87 -25.87 -10.55
      vertex 28.35 -22.3 -9.6
      vertex 26.87 -25.87 -4.55
    endloop
  endfacet
  facet normal 0.5774 0.5774 -0.5774
    outer loop
      vertex 26.87 -19.87 -10.55
      vertex 27.9 -20.9 -10.55
      vertex 28.35 -22.3 -11.5
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex 26.87 -19.87 -10.55
      vertex 28.35 -22.3 -9.6
      vertex 27.9 -20.9 -10.55
    endloop
  endfacet
  facet normal -0.573 -0.5767 -0.5823
    outer loop
      vertex 0 -1.1 14.45
      vertex -0.24 -0.7 14.29
      vertex -0.01 1 12.38
    endloop
  endfacet
  facet normal -0.5774 -0.5774 -0.5774
    outer loop
      vertex 0 -1.1 14.45
      vertex -0.89 -0.21 14.45
      vertex -0.24 -0.7 14.29
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex 0 -1.1 14.45
      vertex -0.57 0.34 15.32
      vertex -0.89 -0.21 14.45
    endloop
  endfacet
  facet normal -0.573 0.5767 -0.5823
    outer loop
      vertex -0.01 1 12.38
      vertex -0.24 2.7 14.29
      vertex 0 3.1 14.45
    endloop
  endfacet
  facet normal -0.5774 0.5774 -0.5774
    outer loop
      vertex 0 3.1 14.45
      vertex -0.24 2.7 14.29
      vertex -0.89 2.21 14.45
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex 0 -1.1 14.45
      vertex 0 1 16.55
      vertex -0.57 0.34 15.32
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex 0 3.1 14.45
      vertex -0.89 2.21 14.45
      vertex -0.57 1.66 15.32
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex 0 3.1 14.45
      vertex -0.57 1.66 15.32
      vertex 0 1 16.55
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex 0 1 16.55
      vertex -0.83 1 15.72
      vertex -0.57 0.34 15.32
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex 0 1 16.55
      vertex -0.57 1.66 15.32
      vertex -0.83 1 15.72
    endloop
  endfacet
  facet normal 0.5687 -0.5761 -0.5872
    outer loop
      vertex 0 -1.1 14.45
      vertex -0.01 1 12.38
      vertex 0.24 -0.7 14.29
    endloop
  endfacet
  facet normal 0.5774 -0.5774 -0.5774
    outer loop
      vertex 0 -1.1 14.45
      vertex 0.24 -0.7 14.29
      vertex 0.89 -0.21 14.45
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex 0 -1.1 14.45
      vertex 0.89 -0.21 14.45
      vertex 0.57 0.34 15.32
    endloop
  endfacet
  facet normal 0.5687 0.5761 -0.5872
    outer loop
      vertex 0 3.1 14.45
      vertex 0.24 2.7 14.29
      vertex -0.01 1 12.38
    endloop
  endfacet
  facet normal 0.5774 0.5774 -0.5774
    outer loop
      vertex 0 3.1 14.45
      vertex 0.89 2.21 14.45
      vertex 0.24 2.7 14.29
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex 0 -1.1 14.45
      vertex 0.57 0.34 15.32
      vertex 0 1 16.55
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex 0 3.1 14.45
      vertex 0.57 1.66 15.32
      vertex 0.89 2.21 14.45
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex 0 3.1 14.45
      vertex 0 1 16.55
      vertex 0.57 1.66 15.32
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex 0 1 16.55
      vertex 0.57 0.34 15.32
      vertex 0.83 1 15.72
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex 0 1 16.55
      vertex 0.83 1 15.72
      vertex 0.57 1.66 15.32
    endloop
  endfacet
  facet normal -0.5907 -0.4658 -0.6589
    outer loop
      vertex -18.98 -18.02 1.44
      vertex -19 -18.32 1.67
      vertex -19.38 -18.22 1.94
    endloop
  endfacet
  facet normal 0.5891 0.4762 -0.6528
    outer loop
      vertex -18.98 -18.02 1.44
      vertex -19 -17.68 1.67
      vertex -18.62 -17.78 1.94
    endloop
  endfacet
  facet normal -0.5668 -0.5837 0.5814
    outer loop
      vertex -19.98 -18.61 3.96
      vertex -20.05 -19.05 3.45
      vertex -19.68 -19.24 3.62
    endloop
  endfacet
  facet normal -0.5774 -0.5774 -0.5774
    outer loop
      vertex -21.1 -18 3.45
      vertex -20.85 -18 3.2
      vertex -20.38 -18.72 3.45
    endloop
  endfacet
  facet normal -0.5774 0.5774 -0.5774
    outer loop
      vertex -21.1 -18 3.45
      vertex -20.77 -17.67 3.45
      vertex -20.85 -18 3.2
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex -21.1 -18 3.45
      vertex -20.38 -18.72 3.45
      vertex -19.98 -18.61 3.96
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex -21.1 -18 3.45
      vertex -19.68 -17.79 4.66
      vertex -20.77 -17.67 3.45
    endloop
  endfacet
  facet normal -0.5567 -0.286 -0.7799
    outer loop
      vertex -19 -20.1 3.45
      vertex -19.68 -19.24 3.62
      vertex -18.88 -19.87 3.28
    endloop
  endfacet
  facet normal 0.922 -0.3209 0.2166
    outer loop
      vertex -19 -20.1 3.45
      vertex -18.88 -19.87 3.28
      vertex -18.79 -18.68 4.66
    endloop
  endfacet
  facet normal 0.5621 0.2915 -0.774
    outer loop
      vertex -19 -15.9 3.45
      vertex -18.32 -16.76 3.62
      vertex -19.12 -16.12 3.28
    endloop
  endfacet
  facet normal -0.9179 0.3271 0.2246
    outer loop
      vertex -19 -15.9 3.45
      vertex -19.12 -16.12 3.28
      vertex -19.21 -17.32 4.66
    endloop
  endfacet
  facet normal 0.5668 0.5837 0.5814
    outer loop
      vertex -18.02 -17.39 3.96
      vertex -17.95 -16.95 3.45
      vertex -18.32 -16.76 3.62
    endloop
  endfacet
  facet normal 0.5774 0.5774 -0.5774
    outer loop
      vertex -16.9 -18 3.45
      vertex -17.15 -18 3.2
      vertex -17.62 -17.28 3.45
    endloop
  endfacet
  facet normal 0.5774 -0.5774 -0.5774
    outer loop
      vertex -16.9 -18 3.45
      vertex -17.23 -18.33 3.45
      vertex -17.15 -18 3.2
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex -16.9 -18 3.45
      vertex -18.32 -18.21 4.66
      vertex -17.23 -18.33 3.45
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex -16.9 -18 3.45
      vertex -17.62 -17.28 3.45
      vertex -18.02 -17.39 3.96
    endloop
  endfacet
  facet normal -0.5774 -0.5774 0.5774
    outer loop
      vertex -21.1 -18 3.45
      vertex -19.98 -18.61 3.96
      vertex -19 -18 5.55
    endloop
  endfacet
  facet normal -0.572 -0.5835 0.5764
    outer loop
      vertex -19 -18 5.55
      vertex -19.98 -18.61 3.96
      vertex -19.68 -19.24 3.62
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex -21.1 -18 3.45
      vertex -19 -18 5.55
      vertex -19.68 -17.79 4.66
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex -19 -18 5.55
      vertex -19.21 -17.32 4.66
      vertex -19.68 -17.79 4.66
    endloop
  endfacet
  facet normal -0.583 -0.5745 0.5745
    outer loop
      vertex -19 -20.1 3.45
      vertex -19 -18 5.55
      vertex -19.68 -19.24 3.62
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex -19 -20.1 3.45
      vertex -18.79 -18.68 4.66
      vertex -19 -18 5.55
    endloop
  endfacet
  facet normal 0.5774 0.5774 0.5774
    outer loop
      vertex -16.9 -18 3.45
      vertex -18.02 -17.39 3.96
      vertex -19 -18 5.55
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex -16.9 -18 3.45
      vertex -19 -18 5.55
      vertex -18.32 -18.21 4.66
    endloop
  endfacet
  facet normal 0.5774 -0.5774 0.5774
    outer loop
      vertex -19 -18 5.55
      vertex -18.79 -18.68 4.66
      vertex -18.32 -18.21 4.66
    endloop
  endfacet
  facet normal 0.583 0.5745 0.5745
    outer loop
      vertex -19 -15.9 3.45
      vertex -19 -18 5.55
      vertex -18.32 -16.76 3.62
    endloop
  endfacet
  facet normal -0.5774 0.5774 0.5774
    outer loop
      vertex -19 -15.9 3.45
      vertex -19.21 -17.32 4.66
      vertex -19 -18 5.55
    endloop
  endfacet
  facet normal 0.572 0.5835 0.5764
    outer loop
      vertex -19 -18 5.55
      vertex -18.02 -17.39 3.96
      vertex -18.32 -16.76 3.62
    endloop
  endfacet
  facet normal -0.759 -0.3635 -0.5402
    outer loop
      vertex -19 -18.32 1.67
      vertex -18.98 -18.02 1.44
      vertex -2.89 -34.11 -10.34
    endloop
  endfacet
  facet normal 0.3167 0.7458 -0.586
    outer loop
      vertex -18.62 -17.78 1.94
      vertex -2.89 -34.11 -10.34
      vertex -18.98 -18.02 1.44
    endloop
  endfacet
  facet normal -0.7313 -0.2699 -0.6264
    outer loop
      vertex -20.2 -19.2 3.45
      vertex -19 -18.32 1.67
      vertex -3.39 -36.01 -8.93
    endloop
  endfacet
  facet normal -0.2989 -0.7414 0.6008
    outer loop
      vertex -20.2 -19.2 3.45
      vertex -3.39 -36.01 -8.93
      vertex -18.88 -19.87 3.28
    endloop
  endfacet
  facet normal 0.2731 0.7324 -0.6237
    outer loop
      vertex -17.8 -16.8 3.45
      vertex -0.99 -33.61 -8.93
      vertex -18.62 -17.78 1.94
    endloop
  endfacet
  facet normal 0.7364 0.2859 0.6131
    outer loop
      vertex -17.15 -18 3.2
      vertex -17.23 -18.33 3.45
      vertex -0.99 -33.61 -8.93
    endloop
  endfacet
  facet normal 0.7287 0.263 0.6324
    outer loop
      vertex -17.8 -16.8 3.45
      vertex -17.15 -18 3.2
      vertex -0.99 -33.61 -8.93
    endloop
  endfacet
  facet normal -0.7319 -0.2713 -0.6251
    outer loop
      vertex -3.39 -36.01 -8.93
      vertex -19 -18.32 1.67
      vertex -2.89 -34.11 -10.34
    endloop
  endfacet
  facet normal -0.2689 -0.7318 0.6262
    outer loop
      vertex -18.88 -19.87 3.28
      vertex -3.39 -36.01 -8.93
      vertex -1.49 -35.51 -7.53
    endloop
  endfacet
  facet normal 0.2715 0.7317 -0.6253
    outer loop
      vertex -18.62 -17.78 1.94
      vertex -0.99 -33.61 -8.93
      vertex -2.89 -34.11 -10.34
    endloop
  endfacet
  facet normal 0.7312 0.2694 0.6267
    outer loop
      vertex -17.23 -18.33 3.45
      vertex -1.49 -35.51 -7.53
      vertex -0.99 -33.61 -8.93
    endloop
  endfacet
  facet normal -0.2594 -0.7275 0.6352
    outer loop
      vertex -18.44 -18.56 4.96
      vertex -18.88 -19.87 3.28
      vertex -1.49 -35.51 -7.53
    endloop
  endfacet
  facet normal 0.7311 0.2692 0.6269
    outer loop
      vertex -18.44 -18.56 4.96
      vertex -1.49 -35.51 -7.53
      vertex -17.23 -18.33 3.45
    endloop
  endfacet
  facet normal -0.279 0.279 0.9189
    outer loop
      vertex -20.2 -19.2 3.45
      vertex -19.68 -19.24 3.62
      vertex -20.05 -19.05 3.45
    endloop
  endfacet
  facet normal -0.27 -0.6998 0.6613
    outer loop
      vertex -20.2 -19.2 3.45
      vertex -18.88 -19.87 3.28
      vertex -19.68 -19.24 3.62
    endloop
  endfacet
  facet normal -0.5858 -0.4967 -0.6405
    outer loop
      vertex -20.2 -19.2 3.45
      vertex -19.38 -18.22 1.94
      vertex -19 -18.32 1.67
    endloop
  endfacet
  facet normal -0.6292 0.6292 0.4564
    outer loop
      vertex -17.8 -16.8 3.45
      vertex -17.95 -16.95 3.45
      vertex -18.02 -17.39 3.96
    endloop
  endfacet
  facet normal 0.7494 0.281 0.5995
    outer loop
      vertex -17.8 -16.8 3.45
      vertex -17.62 -17.28 3.45
      vertex -17.15 -18 3.2
    endloop
  endfacet
  facet normal 0.7275 0.2728 0.6295
    outer loop
      vertex -17.8 -16.8 3.45
      vertex -18.02 -17.39 3.96
      vertex -17.62 -17.28 3.45
    endloop
  endfacet
  facet normal -0.2992 -0.7129 0.6342
    outer loop
      vertex -18.44 -18.56 4.96
      vertex -18.79 -18.68 4.66
      vertex -18.88 -19.87 3.28
    endloop
  endfacet
  facet normal 0.7257 0.2871 0.6252
    outer loop
      vertex -18.44 -18.56 4.96
      vertex -17.23 -18.33 3.45
      vertex -18.32 -18.21 4.66
    endloop
  endfacet
  facet normal -0.6216 0.6216 0.4766
    outer loop
      vertex -18.44 -18.56 4.96
      vertex -18.32 -18.21 4.66
      vertex -18.79 -18.68 4.66
    endloop
  endfacet
  facet normal 0.7366 0.265 -0.6223
    outer loop
      vertex -34.4 -0.2 -8.78
      vertex -35.11 -1.89 -10.34
      vertex -34.64 -0.12 -9.03
    endloop
  endfacet
  facet normal 0.2696 0.7329 0.6246
    outer loop
      vertex -34.41 -0.7 -8.19
      vertex -35.46 -0.22 -8.3
      vertex -36.51 -0.49 -7.53
    endloop
  endfacet
  facet normal 0.7649 0.3912 -0.5117
    outer loop
      vertex -35.11 -1.89 -10.34
      vertex -19 -17.68 1.67
      vertex -18.98 -18.02 1.44
    endloop
  endfacet
  facet normal -0.3355 -0.7509 -0.5688
    outer loop
      vertex -19.38 -18.22 1.94
      vertex -35.11 -1.89 -10.34
      vertex -18.98 -18.02 1.44
    endloop
  endfacet
  facet normal -0.2731 -0.7324 -0.6237
    outer loop
      vertex -20.2 -19.2 3.45
      vertex -37.01 -2.39 -8.93
      vertex -19.38 -18.22 1.94
    endloop
  endfacet
  facet normal -0.7364 -0.2859 0.6131
    outer loop
      vertex -20.85 -18 3.2
      vertex -20.77 -17.67 3.45
      vertex -37.01 -2.39 -8.93
    endloop
  endfacet
  facet normal -0.7287 -0.263 0.6324
    outer loop
      vertex -20.2 -19.2 3.45
      vertex -20.85 -18 3.2
      vertex -37.01 -2.39 -8.93
    endloop
  endfacet
  facet normal 0.7314 0.2697 -0.6264
    outer loop
      vertex -17.8 -16.8 3.45
      vertex -19 -17.68 1.67
      vertex -35.11 -1.89 -10.34
    endloop
  endfacet
  facet normal 0.3077 0.7452 0.5916
    outer loop
      vertex -34.41 -0.7 -8.19
      vertex -19.12 -16.12 3.28
      vertex -17.8 -16.8 3.45
    endloop
  endfacet
  facet normal -0.2715 -0.7317 -0.6253
    outer loop
      vertex -19.38 -18.22 1.94
      vertex -37.01 -2.39 -8.93
      vertex -35.11 -1.89 -10.34
    endloop
  endfacet
  facet normal -0.7312 -0.2694 0.6267
    outer loop
      vertex -20.77 -17.67 3.45
      vertex -36.51 -0.49 -7.53
      vertex -37.01 -2.39 -8.93
    endloop
  endfacet
  facet normal 0.7315 0.2704 -0.6259
    outer loop
      vertex -34.4 -0.2 -8.78
      vertex -17.8 -16.8 3.45
      vertex -35.11 -1.89 -10.34
    endloop
  endfacet
  facet normal 0.2716 0.732 0.6249
    outer loop
      vertex -34.4 -0.2 -8.78
      vertex -34.41 -0.7 -8.19
      vertex -17.8 -16.8 3.45
    endloop
  endfacet
  facet normal 0.27 0.7314 0.6262
    outer loop
      vertex -34.41 -0.7 -8.19
      vertex -36.51 -0.49 -7.53
      vertex -19.56 -17.44 4.96
    endloop
  endfacet
  facet normal -0.7311 -0.2692 0.6269
    outer loop
      vertex -19.56 -17.44 4.96
      vertex -36.51 -0.49 -7.53
      vertex -20.77 -17.67 3.45
    endloop
  endfacet
  facet normal 0.2546 0.7269 0.6378
    outer loop
      vertex -34.41 -0.7 -8.19
      vertex -19.56 -17.44 4.96
      vertex -19.12 -16.12 3.28
    endloop
  endfacet
  facet normal -0.7275 -0.2728 0.6295
    outer loop
      vertex -20.2 -19.2 3.45
      vertex -19.98 -18.61 3.96
      vertex -20.38 -18.72 3.45
    endloop
  endfacet
  facet normal 0.6292 -0.6292 0.4564
    outer loop
      vertex -20.2 -19.2 3.45
      vertex -20.05 -19.05 3.45
      vertex -19.98 -18.61 3.96
    endloop
  endfacet
  facet normal -0.7494 -0.281 0.5995
    outer loop
      vertex -20.2 -19.2 3.45
      vertex -20.38 -18.72 3.45
      vertex -20.85 -18 3.2
    endloop
  endfacet
  facet normal 0.5858 0.4967 -0.6405
    outer loop
      vertex -17.8 -16.8 3.45
      vertex -18.62 -17.78 1.94
      vertex -19 -17.68 1.67
    endloop
  endfacet
  facet normal 0.279 -0.279 0.9189
    outer loop
      vertex -17.8 -16.8 3.45
      vertex -18.32 -16.76 3.62
      vertex -17.95 -16.95 3.45
    endloop
  endfacet
  facet normal 0.2715 0.6937 0.6671
    outer loop
      vertex -17.8 -16.8 3.45
      vertex -19.12 -16.12 3.28
      vertex -18.32 -16.76 3.62
    endloop
  endfacet
  facet normal -0.7257 -0.2871 0.6252
    outer loop
      vertex -19.56 -17.44 4.96
      vertex -20.77 -17.67 3.45
      vertex -19.68 -17.79 4.66
    endloop
  endfacet
  facet normal 0.6216 -0.6216 0.4766
    outer loop
      vertex -19.56 -17.44 4.96
      vertex -19.68 -17.79 4.66
      vertex -19.21 -17.32 4.66
    endloop
  endfacet
  facet normal 0.3024 0.7094 0.6366
    outer loop
      vertex -19.56 -17.44 4.96
      vertex -19.21 -17.32 4.66
      vertex -19.12 -16.12 3.28
    endloop
  endfacet
  facet normal 0.6557 -0.2717 -0.7045
    outer loop
      vertex -35.52 4.52 -10.55
      vertex -36.52 4.57 -11.5
      vertex -27.76 25.71 -11.5
    endloop
  endfacet
  facet normal -0.6528 0.2704 -0.7076
    outer loop
      vertex -36.52 4.57 -11.5
      vertex -36.97 5.97 -10.55
      vertex -28.77 25.77 -10.55
    endloop
  endfacet
  facet normal -0.6527 0.2705 0.7077
    outer loop
      vertex -36.97 5.97 -10.55
      vertex -36.52 4.57 -9.6
      vertex -27.76 25.71 -9.6
    endloop
  endfacet
  facet normal 0.6556 -0.272 0.7044
    outer loop
      vertex -35.52 4.52 -10.55
      vertex -27.31 24.31 -10.55
      vertex -36.52 4.57 -9.6
    endloop
  endfacet
  facet normal -0.6512 0.2698 -0.7093
    outer loop
      vertex -36.52 4.57 -11.5
      vertex -28.77 25.77 -10.55
      vertex -27.76 25.71 -11.5
    endloop
  endfacet
  facet normal 0.6524 -0.2707 -0.7079
    outer loop
      vertex -27.76 25.71 -11.5
      vertex -27.31 24.31 -10.55
      vertex -35.52 4.52 -10.55
    endloop
  endfacet
  facet normal 0.6527 -0.2705 0.7077
    outer loop
      vertex -36.52 4.57 -9.6
      vertex -27.31 24.31 -10.55
      vertex -27.76 25.71 -9.6
    endloop
  endfacet
  facet normal -0.6512 0.2697 0.7094
    outer loop
      vertex -36.97 5.97 -10.55
      vertex -27.76 25.71 -9.6
      vertex -28.77 25.77 -10.55
    endloop
  endfacet
  facet normal -0.2704 -0.6528 -0.7076
    outer loop
      vertex -24.77 -27.77 -10.55
      vertex -3.57 -35.52 -11.5
      vertex -4.97 -35.97 -10.55
    endloop
  endfacet
  facet normal -0.2705 -0.6527 0.7077
    outer loop
      vertex -24.71 -26.76 -9.6
      vertex -4.97 -35.97 -10.55
      vertex -3.57 -35.52 -9.6
    endloop
  endfacet
  facet normal -0.2698 -0.6512 -0.7093
    outer loop
      vertex -24.71 -26.76 -11.5
      vertex -3.57 -35.52 -11.5
      vertex -24.77 -27.77 -10.55
    endloop
  endfacet
  facet normal 0.2707 0.6524 -0.7079
    outer loop
      vertex -24.71 -26.76 -11.5
      vertex -23.31 -26.31 -10.55
      vertex -3.52 -34.52 -10.55
    endloop
  endfacet
  facet normal -0.2697 -0.6512 0.7094
    outer loop
      vertex -4.97 -35.97 -10.55
      vertex -24.71 -26.76 -9.6
      vertex -24.77 -27.77 -10.55
    endloop
  endfacet
  facet normal 0.2705 0.6527 0.7077
    outer loop
      vertex -23.31 -26.31 -10.55
      vertex -24.71 -26.76 -9.6
      vertex -3.57 -35.52 -9.6
    endloop
  endfacet
  facet normal 0.2717 0.6557 -0.7045
    outer loop
      vertex -3.57 -35.52 -11.5
      vertex -24.71 -26.76 -11.5
      vertex -3.52 -34.52 -10.55
    endloop
  endfacet
  facet normal 0.272 0.6556 0.7044
    outer loop
      vertex -23.31 -26.31 -10.55
      vertex -3.57 -35.52 -9.6
      vertex -3.52 -34.52 -10.55
    endloop
  endfacet
  facet normal 0.6556 -0.2718 0.7045
    outer loop
      vertex 36.97 -3.97 -10.55
      vertex 28.35 -22.3 -9.6
      vertex 29.35 -22.35 -10.55
    endloop
  endfacet
  facet normal -0.6526 0.2705 -0.7078
    outer loop
      vertex 27.9 -20.9 -10.55
      vertex 35.52 -2.52 -10.55
      vertex 28.35 -22.3 -11.5
    endloop
  endfacet
  facet normal 0.6557 -0.2715 -0.7045
    outer loop
      vertex 29.35 -22.35 -10.55
      vertex 28.35 -22.3 -11.5
      vertex 36.52 -2.57 -11.5
    endloop
  endfacet
  facet normal -0.6528 0.2703 0.7076
    outer loop
      vertex 27.9 -20.9 -10.55
      vertex 28.35 -22.3 -9.6
      vertex 36.52 -2.57 -9.6
    endloop
  endfacet
  facet normal 0.6526 -0.2705 -0.7078
    outer loop
      vertex 36.52 -2.57 -11.5
      vertex 36.97 -3.97 -10.55
      vertex 29.35 -22.35 -10.55
    endloop
  endfacet
  facet normal -0.6557 0.2715 -0.7045
    outer loop
      vertex 28.35 -22.3 -11.5
      vertex 35.52 -2.52 -10.55
      vertex 36.52 -2.57 -11.5
    endloop
  endfacet
  facet normal 0.6528 -0.2703 0.7076
    outer loop
      vertex 28.35 -22.3 -9.6
      vertex 36.97 -3.97 -10.55
      vertex 36.52 -2.57 -9.6
    endloop
  endfacet
  facet normal -0.6556 0.2718 0.7045
    outer loop
      vertex 35.52 -2.52 -10.55
      vertex 27.9 -20.9 -10.55
      vertex 36.52 -2.57 -9.6
    endloop
  endfacet
  facet normal 0.2706 -0.6525 -0.7078
    outer loop
      vertex -24.71 28.76 -11.5
      vertex -2.16 38.11 -11.5
      vertex -23.31 28.31 -10.55
    endloop
  endfacet
  facet normal -0.27 0.6511 0.7093
    outer loop
      vertex -24.77 29.77 -10.55
      vertex -24.71 28.76 -9.6
      vertex -2.16 38.11 -9.6
    endloop
  endfacet
  facet normal 0.2705 -0.6526 0.7077
    outer loop
      vertex -23.31 28.31 -10.55
      vertex -2.1 37.1 -10.55
      vertex -24.71 28.76 -9.6
    endloop
  endfacet
  facet normal -0.2699 0.6512 -0.7093
    outer loop
      vertex -24.71 28.76 -11.5
      vertex -24.77 29.77 -10.55
      vertex -3.56 38.56 -10.55
    endloop
  endfacet
  facet normal 0.2699 -0.6512 -0.7093
    outer loop
      vertex -2.1 37.1 -10.55
      vertex -23.31 28.31 -10.55
      vertex -2.16 38.11 -11.5
    endloop
  endfacet
  facet normal -0.2706 0.6525 -0.7078
    outer loop
      vertex -24.71 28.76 -11.5
      vertex -3.56 38.56 -10.55
      vertex -2.16 38.11 -11.5
    endloop
  endfacet
  facet normal 0.27 -0.6511 0.7093
    outer loop
      vertex -2.1 37.1 -10.55
      vertex -2.16 38.11 -9.6
      vertex -24.71 28.76 -9.6
    endloop
  endfacet
  facet normal -0.2705 0.6526 0.7077
    outer loop
      vertex -24.77 29.77 -10.55
      vertex -2.16 38.11 -9.6
      vertex -3.56 38.56 -10.55
    endloop
  endfacet
  facet normal -0.6527 -0.2705 -0.7077
    outer loop
      vertex -27.76 -23.71 -11.5
      vertex -36.97 -3.97 -10.55
      vertex -36.52 -2.57 -11.5
    endloop
  endfacet
  facet normal 0.6556 0.272 -0.7044
    outer loop
      vertex -35.52 -2.52 -10.55
      vertex -27.31 -22.31 -10.55
      vertex -36.52 -2.57 -11.5
    endloop
  endfacet
  facet normal -0.6528 -0.2704 0.7076
    outer loop
      vertex -36.97 -3.97 -10.55
      vertex -28.77 -23.77 -10.55
      vertex -36.52 -2.57 -9.6
    endloop
  endfacet
  facet normal 0.6557 0.2717 0.7045
    outer loop
      vertex -27.76 -23.71 -9.6
      vertex -35.52 -2.52 -10.55
      vertex -36.52 -2.57 -9.6
    endloop
  endfacet
  facet normal -0.6512 -0.2697 -0.7094
    outer loop
      vertex -28.77 -23.77 -10.55
      vertex -36.97 -3.97 -10.55
      vertex -27.76 -23.71 -11.5
    endloop
  endfacet
  facet normal 0.6527 0.2705 -0.7077
    outer loop
      vertex -27.76 -23.71 -11.5
      vertex -36.52 -2.57 -11.5
      vertex -27.31 -22.31 -10.55
    endloop
  endfacet
  facet normal -0.6512 -0.2698 0.7093
    outer loop
      vertex -27.76 -23.71 -9.6
      vertex -36.52 -2.57 -9.6
      vertex -28.77 -23.77 -10.55
    endloop
  endfacet
  facet normal 0.6524 0.2707 0.7079
    outer loop
      vertex -27.31 -22.31 -10.55
      vertex -35.52 -2.52 -10.55
      vertex -27.76 -23.71 -9.6
    endloop
  endfacet
  facet normal 0.2711 -0.6542 -0.706
    outer loop
      vertex 5.77 -36.77 -10.55
      vertex 2.83 -35.83 -12.55
      vertex 24.04 -27.04 -12.55
    endloop
  endfacet
  facet normal 0.2709 -0.6546 0.7058
    outer loop
      vertex 24.16 -29.16 -10.55
      vertex 2.83 -35.83 -8.55
      vertex 5.77 -36.77 -10.55
    endloop
  endfacet
  facet normal -0.2701 0.6526 -0.708
    outer loop
      vertex 2.71 -33.71 -10.55
      vertex 21.1 -26.1 -10.55
      vertex 2.83 -35.83 -12.55
    endloop
  endfacet
  facet normal -0.2704 0.6525 0.7079
    outer loop
      vertex 2.71 -33.71 -10.55
      vertex 2.83 -35.83 -8.55
      vertex 24.04 -27.04 -8.55
    endloop
  endfacet
  facet normal -0.2711 0.6542 -0.706
    outer loop
      vertex 2.83 -35.83 -12.55
      vertex 21.1 -26.1 -10.55
      vertex 24.04 -27.04 -12.55
    endloop
  endfacet
  facet normal -0.2709 0.6546 0.7058
    outer loop
      vertex 2.71 -33.71 -10.55
      vertex 24.04 -27.04 -8.55
      vertex 21.1 -26.1 -10.55
    endloop
  endfacet
  facet normal 0.2701 -0.6526 -0.708
    outer loop
      vertex 24.04 -27.04 -12.55
      vertex 24.16 -29.16 -10.55
      vertex 5.77 -36.77 -10.55
    endloop
  endfacet
  facet normal 0.2704 -0.6525 0.7079
    outer loop
      vertex 2.83 -35.83 -8.55
      vertex 24.16 -29.16 -10.55
      vertex 24.04 -27.04 -8.55
    endloop
  endfacet
endsolid chord
```

The path is **0 → 4 → 6 → 7**. The two shortcuts save four hops compared with walking the ring one peer at a time.

</details>

<details>
<summary><strong>More systems projects</strong> &nbsp; · &nbsp; Operating systems and networking</summary>

- [xv6 synchronization](https://github.com/Aashcharya1/threads_synchronization_OS) · Kernel barriers, user-level threads and spinlocks.
- [TCP publish–subscribe broker](https://github.com/Aashcharya1/Publisher-Subscriber-System) · Topic routing and concurrent client connections with `poll()`.
- [Reliable file transfer](https://github.com/Aashcharya1/Reliable-TCP-File-Transfer) · TCP framing, chunked streaming and throughput measurements.

</details>

## Competitive programming

<p align="center">
  <a href="https://leetcode.com/u/aashcharya/"><img src="https://readme-typing-svg.demolab.com/?font=Chakra+Petch&amp;weight=700&amp;size=23&amp;duration=2000&amp;pause=2550&amp;color=E9B9FF&amp;center=true&amp;vCenter=true&amp;width=435&amp;height=40&amp;lines=LEETCODE++%2F++2181%3BGUARDIAN++%2F++TOP+~1%25&amp;repeat=true&amp;background=241536" width="48%" alt="LeetCode Guardian · 2181 peak rating"></a>
  <a href="https://codeforces.com/profile/aashcharyagorakh"><img src="https://readme-typing-svg.demolab.com/?font=Chakra+Petch&amp;weight=700&amp;size=23&amp;duration=2000&amp;pause=2550&amp;color=FFB2D9&amp;center=true&amp;vCenter=true&amp;width=435&amp;height=40&amp;lines=CODEFORCES++%2F++1866%3BEXPERT++%2F++ROUND+1042++%23469&amp;repeat=true&amp;background=33162A" width="48%" alt="Codeforces Expert · 1866 peak rating"></a>
</p>

I’ve solved **1,500+ problems** across [LeetCode](https://leetcode.com/u/aashcharya/), [Codeforces](https://codeforces.com/profile/aashcharyagorakh) and [GeeksforGeeks](https://www.geeksforgeeks.org/user/aashcharya10/). [My C++ contest template](https://github.com/Aashcharya1/CP_template-Codeforces)

| Competition | Result |
| :-- | :-- |
| [LeetCode](https://leetcode.com/u/aashcharya/) | **Guardian · 2181 peak** · Top ~1% globally. 830+ problems solved, including 140+ Hard. |
| [Codeforces](https://codeforces.com/profile/aashcharyagorakh) | **Expert · 1866 peak** · Global rank **469** in Round 1042 (Div. 3). |
| ICPC Asia Chennai 2026 | **Onsite regionalist** · Our team solved five problems. |
| [Meta Hacker Cup 2025](https://www.facebook.com/codingcompetitions/hacker-cup/2025/certificate/586616420587065) | **796th** worldwide in Round 1 and **1,498th** in Round 2. |
| Flipkart GRiD 7.0 | **National semifinalist** |
| International Invitational Math Optimization Challenge 2025 | **Recognition distinction** · Team MiBombo, 137th of 209 teams. |

<details>
<summary><strong>LeetCode milestones</strong> &nbsp; · &nbsp; 500 Days badge</summary>

I earned the **365 Days** and **500 Days** cumulative badges, plus annual badges for **100 days in 2024**, **50 and 200 days in 2025**, and **100 days in 2026**. My 2024 Rewind recorded 184 solves.

</details>

## Experience

**MongoDB · Software Engineer Intern · 2026**  
I automated OS onboarding across four repositories, cutting the process from **4–6 weeks to 1 week**. A glibc rule narrowed the Evergreen CI matrix from 2,500 tasks to 200 and cut compute costs by **98%**. My Go pipeline saved **15+ hours a week** by turning test failures into pull requests and Jira updates.

**IIT Jodhpur · Data Structures & Algorithms TA and Lab Instructor · 2026**  
I wrote stress tests for 50+ student submissions and led C++ debugging sessions on graph traversal, memoization and dynamic programming.

**CyberUltron Consulting · Software Development Intern · 2025–26**  
I built a FastAPI backend with Celery and Redis queues that cut scan dispatch latency by **40%**. I also improved query retrieval performance by **50%** in the analytics pipeline.

<p align="center">
  <a href="https://aashcharya-portfolio.vercel.app/"><strong>View portfolio ↗</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/Aashcharya1?tab=repositories">All repositories</a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/aashcharya-gorakh-a764a2287/">Connect on LinkedIn</a>
</p>

<!-- Animated objects from https://github.com/kpab/three-readme
MIT License

Copyright (c) 2026 kpab

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
-->
