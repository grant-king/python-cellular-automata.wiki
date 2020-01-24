To set a timer, use the set_timer method of the StepClock helper class of the Control object, which must be instantiated when configuring a new simulation.


`

    pygame.init()

    clock = pygame.time.Clock()
    main_window = pygame.display.set_mode(SCREEN_SIZE)
    
    grid = Grid(CELL_SIZE, 'coral', aging=1)
    control = Control(grid)
    
    control.capture.load_image("D:/chaos/extra/smoothie.png")
    control.step_clock.set_timer(QUIT, 650) #auto off
    control.step_clock.set_timer(control.PERFSTATSEVENT, 10) #track and log performance
    #set your event timer here, as above
    
    while control.running:
        grid.update()
        pygame.display.set_caption(f'{grid.rule_set.name} step {grid.rule_set.run_ticks}')
        pygame.display.flip()
    
    pygame.quit()

`

If you would like to trigger some custom process that can be added to the Pygame event queue every so often, you could accomplish this by adding a custom event type to Control class.

Add it below the custom events in the Control class defined in ca_models.py. 

`

    class Control:
        def __init__(self, grid):
            self.capture = Capture(grid)
            self.step_clock = StepClock()
            self.STATESHOTEVENT = USEREVENT + 1
            self.PERFSTATSEVENT = USEREVENT + 2
            #Define a variable and value for your custom event here, as above
`

Then add your custom handler method call to the listen method of the Control class, after the conditional calls to the other custom handler types.

`

    def listen(self):
    #listen for button presses and refer to handlers
        for event in self.events:
            if event.type == KEYDOWN:
                if event.key == K_l:
                    self.load_state_handler()
                if event.key == K_i:
                    self.load_image_handler()
                if event.key == K_r:
                    self.change_ruleset_handler()
                if event.key == K_s:
                    self.save_image_handler()
                if event.key == K_t:
                    self.set_timer_handler()
            if event.type == self.STATESHOTEVENT:
                self.state_shot_handler()
            if event.type == self.PERFSTATSEVENT:
                self.performance_event_handler()

  
`

Define your custom handler method after the other handlers at the end of this Control class.