# Instalación de Julia
* If you use some distribution based on Debian, use apt-get: 

    ```
    sudo apt-get install julia
    ```
* If you use other distributions go to [Julia](http://julialang.org/downloads/platform.html) 
* If you use OSx download julia for mac: [Julia](http://julialang.org/downloads/)


# Run a file
If you have a text file containing Julia code, you can run it from the command-line:

<p>
<pre class="listing">
username@Machine: ~/directory$ <b> julia file.jl</b>
</pre>
[Manual](http://docs.julialang.org/en/release-0.4/manual/getting-started/) 

#IJulia
First step install python [sudo apt-get install python]

If you already have python follow the next steps:


* If you use some distribution based on Debian, use apt-get: 


    ```
    sudo apt-get install ipython-notebook python-numpy python-scipy python-matplotlib ipython ipython-notebook python-pandas python-sympy python-nose
    ```
*  If you use OSx launch anaconda
* Follow the next steps:
  1. Open terminal
  2. Type julia
  3. In julia type: 

    ```julia
    julia> Pkg.add("IJulia")
    julia> Pkg.update()
    ```
* Launch julia and type in command line:


    ```julia
    julia> using IJulia
    julia> notebook()
    ```
![Command line](http://i.imgur.com/fmX0JCB.png)

* More information in [IJulia GitHub](https://github.com/JuliaLang/IJulia.jl)
#Using Juliabox
Run Julia from the Browser. Not since setup.
Go to [Juliabox](https://www.juliabox.org/) and sign in with google account and follow the next steps:

* Go to sync and paste in git repositories, click + ![Juliabox](http://i.imgur.com/40JV4Rz.png)
* Now we have our folder ![Cosmicrays folder](http://i.imgur.com/NGn6FV1.png)
* Open and run the notebooks ![Notebooks](http://i.imgur.com/AJEqAA4.png)
