<picture>
  <source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/theshivrajgurjar/theshivrajgurjar/main/art/portrait-mobile.jpg">
  <img src="https://raw.githubusercontent.com/theshivrajgurjar/theshivrajgurjar/main/art/portrait.jpg" width="100%" alt="Shivraj Gurjar · India · IST (UTC+05:30) · AI and technology. A gold-and-charcoal portrait woven with orbital lines and circuitry.">
</picture>

I like giving small models problems I can check by hand. With **Oasis**, I can read the expression behind an answer. With **Arjuna**, I can change the rule behind a sequence and see what the network learns.

[theshivrajgurjar@gmail.com](mailto:theshivrajgurjar@gmail.com) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/theshivrajgurjar/) &nbsp;·&nbsp; [Hugging Face](https://huggingface.co/shivrajgurjar)

<details>
<summary><strong>Open my terminal portrait</strong></summary>

```text
                   ..::==:==++=:..
                  ..::....::++++=:...
                 .           ==++==::::             shivraj@india  ~  $ whoami
               ...       .   .:::=++::...
              ......            ..:=+=:::.          name       Shivraj Gurjar
                      ...       ....:+==:...
        ...  .      ...          ..::=+=:...        base       India
       ==::..    ....               .:==::...       timezone   IST  /  UTC+05:30
      :=::..                        .:==::...
     :.....               .:.       :+=:....        interests  AI and technology
     ... .             ..::=:       .+=......
     ......           .::=++=.     .:::......       tools      Python, PyTorch, Gradio
     :::=::..        ..:::===.    .:::::......
     +++=:...              .:=:. .:++=:::......     projects   Oasis  /  Arjuna
     +**...         ::    .:+##+::====::::.....
     :=+=:.         :+==::=+*@#===:::::::::::..     email      theshivrajgurjar@gmail.com
     =++:=:.       .=**+=+++#@*===::::=::::...      linkedin   theshivrajgurjar
     **=.....       .==+=++*##=====:::==::...       hub        huggingface.co/shivrajgurjar
      : ......        :=++**#*+++====:::......
                    .....+**#*+*+==+==::.
                     .::=+*#@##*****+=::
                   ..:====.:*@@@#***+++=
                   ..:::=.   :+#*=:=+=+
                     .:==      .=+=:::
                   ...:=.        .===:
                    ...:           .:
                      ..
```

</details>

## Selected experiments

<a href="https://github.com/theshivrajgurjar/Project-Oasis-1.58Bit-Engine"><img src="https://raw.githubusercontent.com/theshivrajgurjar/theshivrajgurjar/main/art/oasis.jpg" width="100%" alt="Project Oasis. An example packed byte, 00 01 10 01, decodes to weights −1, 0, +1, 0."></a>

**How small can a reasoning engine get?** Oasis pairs a recurrent PyTorch model with a symbolic evaluator. The packed checkpoint fits in 8.50 MiB. Its Gradio interface shows the answer, the expression it evaluated, and whether the result came from the neural core or memory.

[Explore Oasis](https://github.com/theshivrajgurjar/Project-Oasis-1.58Bit-Engine) &nbsp;·&nbsp; [Inspect the weight decoder](https://github.com/theshivrajgurjar/Project-Oasis-1.58Bit-Engine/blob/main/oasis_laptop_cli.py#L122-L127) &nbsp;·&nbsp; [Open the Gradio source](https://github.com/theshivrajgurjar/Project-Oasis-1.58Bit-Engine/blob/main/oasis_web_ui.py)

<a href="https://github.com/theshivrajgurjar/project-arjuna-tphpn"><img src="https://raw.githubusercontent.com/theshivrajgurjar/theshivrajgurjar/main/art/arjuna.jpg" width="100%" alt="Project Arjuna. Each mark locates a member of its published 32-element Sidon set, from 1 to 903."></a>

**Can a network learn the rule behind a sequence?** Arjuna explores this with local weight updates and synthetic arithmetic sequences. The marks above come from a separate number-theory result in the repository. Pick any two values, even the same value twice, and their sum identifies that unordered pair uniquely.

[Explore Arjuna](https://github.com/theshivrajgurjar/project-arjuna-tphpn) &nbsp;·&nbsp; [Read the sequence generator](https://github.com/theshivrajgurjar/project-arjuna-tphpn/blob/main/arjuna_tphpn_engine.py#L460-L483) &nbsp;·&nbsp; [Inspect the set](https://github.com/theshivrajgurjar/project-arjuna-tphpn/blob/main/discoveries_manifest.json)
