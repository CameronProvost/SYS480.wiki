<html>
<body>
<!--StartFragment--><h1 data-start="595" data-end="617" class="">6.1 BlueX Networking</h1>
<p data-start="619" data-end="712" class="">Here is the updated <code data-start="639" data-end="655">480-utils.psm1</code> with the new <code data-start="669" data-end="677">Get-IP</code> and <code data-start="682" data-end="695">New-Network</code> functions added.</p>
<p data-start="714" data-end="817" class=""><strong data-start="714" data-end="729">Demo Video:</strong><br data-start="729" data-end="732">
👉 [Insert your link to the demo video showing Get-IP and New-Network functions here]</p>
<hr data-start="819" data-end="822" class="">
<h1 data-start="824" data-end="865" class="">6.2 blueX-fw and more utility functions</h1>
<p data-start="867" data-end="956" class="">Here is the creation of blue1-fw using the <code data-start="910" data-end="924">Linked Clone</code> function from <code data-start="939" data-end="955">480-utils.psm1</code>.</p>
<p data-start="958" data-end="1100" class=""><strong data-start="958" data-end="998">Screenshot of Linked Clone Creation:</strong><br data-start="998" data-end="1001">
👉 <img alt="Insert your linked clone screenshot here" data-start="1004" data-end="1100" src="https://github.com/YOURUSERNAME/YOURREPO/assets/..."></p>
<p data-start="1102" data-end="1125" class="">This demo video covers:</p>
<ul data-start="1126" data-end="1279">
<li data-start="1126" data-end="1145" class="">
<p data-start="1128" data-end="1145" class=""><code data-start="1128" data-end="1136">Get-IP</code> function</p>
</li>
<li data-start="1146" data-end="1170" class="">
<p data-start="1148" data-end="1170" class=""><code data-start="1148" data-end="1161">New-Network</code> function</p>
</li>
<li data-start="1171" data-end="1209" class="">
<p data-start="1173" data-end="1209" class="">Cloning vyos.base to create blue1-fw</p>
</li>
<li data-start="1210" data-end="1254" class="">
<p data-start="1212" data-end="1254" class=""><code data-start="1212" data-end="1222">Start-VM</code> and <code data-start="1227" data-end="1236">Stop-VM</code> utility functions</p>
</li>
<li data-start="1255" data-end="1279" class="">
<p data-start="1257" data-end="1279" class=""><code data-start="1257" data-end="1270">Set-Network</code> function</p>
</li>
</ul>
<p data-start="1281" data-end="1373" class=""><strong data-start="1281" data-end="1296">Demo Video:</strong><br data-start="1296" data-end="1299">
👉 [Insert your link to the full demo video showing deliverables 1-4 here]</p>
<hr data-start="1375" data-end="1378" class="">
<h1 data-start="1380" data-end="1398" class="">6.3 Ansible Ping</h1>
<p data-start="1400" data-end="1469" class="">First, two new directories were created inside the GitHub repository:</p>
<ul data-start="1470" data-end="1497">
<li data-start="1470" data-end="1481" class="">
<p data-start="1472" data-end="1481" class=""><code data-start="1472" data-end="1481">ansible</code></p>
</li>
<li data-start="1482" data-end="1497" class="">
<p data-start="1484" data-end="1497" class=""><code data-start="1484" data-end="1497">inventories</code></p>
</li>
</ul>
<p data-start="1499" data-end="1582" class="">Then, the following commands were run to install the required Ansible dependencies:</p>
<pre class="overflow-visible!" data-start="1584" data-end="1744"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">bash</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
</span></span></code></div></div></pre>
<p data-start="1746" data-end="1895" class="">An inventory file <code data-start="1764" data-end="1783">fw-blue1-vars.txt</code> was created inside the <code data-start="1807" data-end="1820">inventories</code> directory, containing connection and configuration variables for blue1-fw.</p>
<p data-start="1897" data-end="1932" class=""><strong data-start="1897" data-end="1932">Example of <code data-start="1910" data-end="1929">fw-blue1-vars.txt</code>:</strong></p>
<pre class="overflow-visible!" data-start="1934" data-end="2212"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">ini</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-ini"><span><span><span class="hljs-section">[vyos]</span></span><span>
blue1-fw </span><span><span class="hljs-attr">ansible_host</span></span><span>=</span><span><span class="hljs-number">10.0</span></span><span>.</span><span><span class="hljs-number">17.101</span></span><span> ansible_user=vyos ansible_password=vyos hostname=fw-blue1 mac=</span><span><span class="hljs-number">00</span></span><span>:</span><span><span class="hljs-number">50</span></span><span>:</span><span><span class="hljs-number">56</span></span><span>:aa:bb:cc wan_ip=</span><span><span class="hljs-number">10.0</span></span><span>.</span><span><span class="hljs-number">17.200</span></span><span> lan_ip=</span><span><span class="hljs-number">10.0</span></span><span>.</span><span><span class="hljs-number">5.2</span></span><span> lan=</span><span><span class="hljs-number">10.0</span></span><span>.</span><span><span class="hljs-number">5.2</span></span><span>/</span><span><span class="hljs-number">24</span></span><span> nameserver=</span><span><span class="hljs-number">10.0</span></span><span>.</span><span><span class="hljs-number">17.4</span></span><span> gateway=</span><span><span class="hljs-number">10.0</span></span><span>.</span><span><span class="hljs-number">17.2</span></span><span>

</span><span><span class="hljs-section">[vyos:vars]</span></span><span>
</span><span><span class="hljs-attr">ansible_python_interpreter</span></span><span>=/usr/bin/python3
</span></span></code></div></div></pre>
<p data-start="2214" data-end="2278" class="">A successful Ansible ping confirmed that blue1-fw was reachable.</p>
<p data-start="2280" data-end="2432" class=""><strong data-start="2280" data-end="2322">Screenshot of successful Ansible Ping:</strong><br data-start="2322" data-end="2325">
👉 <img alt="Insert your Ansible ping success screenshot here" data-start="2328" data-end="2432" src="https://github.com/YOURUSERNAME/YOURREPO/assets/..."></p>
<hr data-start="2434" data-end="2437" class="">
<h1 data-start="2439" data-end="2463" class="">6.4 VyOS Configuration</h1>
<p data-start="2465" data-end="2563" class="">A snapshot of blue1-fw was created called <strong data-start="2507" data-end="2525">Before Ansible</strong> to allow easy reverting if necessary.</p>
<p data-start="2565" data-end="2629" class="">A manual configuration was initially applied to blue1-fw to set:</p>
<ul data-start="2630" data-end="2737">
<li data-start="2630" data-end="2663" class="">
<p data-start="2632" data-end="2663" class="">Static WAN and LAN IP addresses</p>
</li>
<li data-start="2664" data-end="2681" class="">
<p data-start="2666" data-end="2681" class="">Default Gateway</p>
</li>
<li data-start="2682" data-end="2698" class="">
<p data-start="2684" data-end="2698" class="">DNS Forwarding</p>
</li>
<li data-start="2699" data-end="2726" class="">
<p data-start="2701" data-end="2726" class="">NAT outbound masquerading</p>
</li>
<li data-start="2727" data-end="2737" class="">
<p data-start="2729" data-end="2737" class="">Hostname</p>
</li>
</ul>
<p data-start="2739" data-end="2813" class="">These configurations were exported into a template for Ansible deployment.</p>
<p data-start="2815" data-end="2847" class=""><strong data-start="2815" data-end="2847">Files created for this step:</strong></p>
<div class="group pointer-events-none relative flex justify-center *:pointer-events-auto"><span class="pointer-events-none absolute start-full top-4 z-10 hidden h-full w-fit ps-2 md:block" data-state="closed"><button class="hover:bg-token-main-surface-secondary text-token-text-secondary pointer-events-auto rounded-lg px-1 py-1 opacity-0 transition-opacity duration-200 group-focus-within:opacity-100 group-hover:opacity-100"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span><div class="tableContainer horzScrollShadows relative">
File | Purpose
-- | --
ansible/config.boot.j2 | Jinja2 template that dynamically applies static IPs, gateway, DNS, NAT, hostname, and password settings.
ansible/vyos-config.yaml | Ansible Playbook that uploads the config.boot.j2, prompts for a new password, hashes the password, applies the config, and reboots the router.
ansible/inventories/fw-blue1-vars.txt | Inventory file containing blue1-fw connection details and deployment variables.

</div></div>
<p data-start="3321" data-end="3360" class="">Ansible dependencies were updated with:</p>
<pre class="overflow-visible!" data-start="3362" data-end="3406"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">bash</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>sudo apt install python3-passlib
</span></span></code></div></div></pre>
<p data-start="3408" data-end="3467" class="">to allow secure password hashing during playbook execution.</p>
<hr data-start="3469" data-end="3472" class="">
<h1 data-start="3474" data-end="3498" class="">Playbook Demonstration</h1>
<p data-start="3500" data-end="3795" class="">Before running the Ansible playbook, the <code data-start="3541" data-end="3549">Get-IP</code> function was used to retrieve the current IP address of blue1-fw.<br data-start="3615" data-end="3618">
After the playbook completed and the router rebooted, the <code data-start="3676" data-end="3684">Get-IP</code> function was used again to confirm that the router was now correctly using its static WAN IP of <code data-start="3781" data-end="3794">10.0.17.200</code>.</p>
<p data-start="3797" data-end="3828" class=""><strong data-start="3797" data-end="3828">Screenshots to insert here:</strong></p>
<ul data-start="3829" data-end="4012">
<li data-start="3829" data-end="3871" class="">
<p data-start="3831" data-end="3871" class="">Get-IP function output <em data-start="3854" data-end="3862">before</em> playbook</p>
</li>
<li data-start="3872" data-end="3912" class="">
<p data-start="3874" data-end="3912" class="">Ansible playbook successful run output</p>
</li>
<li data-start="3913" data-end="3954" class="">
<p data-start="3915" data-end="3954" class="">Get-IP function output <em data-start="3938" data-end="3945">after</em> playbook</p>
</li>
<li data-start="3955" data-end="4012" class="">
<p data-start="3957" data-end="4012" class="">(Optional) SSH into blue1-fw and show <code data-start="3995" data-end="4012">show interfaces</code></p>
</li>
</ul>
<hr data-start="4014" data-end="4017" class="">
<h1 data-start="4019" data-end="4031" class="">Reflection</h1>
<p data-start="4033" data-end="4126" class="">This milestone involved multiple moving pieces across both PowerCLI and Ansible automation.</p>
<p data-start="4128" data-end="4458" class="">One challenge faced was properly rendering dynamic variables inside the <code data-start="4200" data-end="4216">config.boot.j2</code> template, especially with password hashing for secure VyOS user authentication. This was solved by carefully correcting YAML indentation in the Ansible playbook and ensuring the <code data-start="4395" data-end="4412">python3-passlib</code> package was installed for password hashing.</p>
<p data-start="4460" data-end="4678" class="">Another challenge was ensuring blue1-fw was reachable throughout the deployment process. Regular use of the <code data-start="4568" data-end="4576">Get-IP</code> function helped monitor the current IP address during transitions between DHCP and static addressing.</p>
<p data-start="4680" data-end="4892" class="">This milestone deepened my understanding of automating virtual networking infrastructure across different platforms, and provided valuable experience in troubleshooting real-world Ansible and VyOS configurations.</p><!--EndFragment-->
</body>
</html>
