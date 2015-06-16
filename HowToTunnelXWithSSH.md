# How To Tunnel X With SSH

As of Ubuntu 8.04 all you have to do is use the -X parameter with SSH. Then just run a X program.

To run Firefox remotely use the following command or it will still open a local instance:
```
firefox -no-remote &
```

To go from machine A -> B -> C set up port forwarding:
```
ssh -L 2222:hostc:22 hostb
```
Then in another terminal
```
ssh -p 2222 -X localhost
```

On Windows install XMing.

More info at:
* http://www.cag.lcs.mit.edu/~wentzlaf/faq/ssh_X.html - basics
* http://linux.ucla.edu/pipermail/linux/2002-October/007688.html - A -> B -> C
* http://gears.aset.psu.edu/hpc/guides/xming/ - from Windows

There is also an attached ruby/applescript to do this for you.

```
#!ruby

#!/usr/bin/ruby
def ask_with(app, question, button_text)
  script_response = %x[osascript -e 'tell app \"#{app}\" to display dialog \"#{question}\" buttons {\"#{button_text}\"} default button 1 default answer \"\" with answer with icon 1 with title \"SSH Tunnel\"']
  script_response.chomp[14...(script_response.chomp.length - (button_text.length + 18))]
end

remote_address  = ask_with "Terminal", "What is the remote server address?", "Next"
forward_address = ask_with "Terminal", "What is the address you want to forward from?", "Next"
forward_port    = ask_with "Terminal", "What port do you want to forward?", "Next"
local_port      = ask_with "Terminal", "What local port do you want to use to connect?", "Start Remote Tunnel"

command = "ssh -L #{local_port}:#{forward_address}:#{forward_port} #{remote_address}"

puts "Starting tunnel using command: #{command}"
puts "Tunnel is running on port: #{local_port}. Press control+d to stop tunnel."

%x[#{command}]
```