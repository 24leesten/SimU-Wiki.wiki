# Simulation Output Protocol (SOP)

    HTML
    {
      "type" : "html",
      "html" : string,
      "required_files" : array  # This is an array of strings that are relative file paths
                                # for any file required by the html (i.e., css, javascript,
                                # img, …).
    }
    
    Text
    {
      "type" : "text",
      "text" : string
    }
    
    Image
    {
      "type" : "img",
      "image" : string,  # This is a relative file path to the image you want to display
      "width" : int,
      "height" : int
    }