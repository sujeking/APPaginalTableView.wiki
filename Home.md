> <APPaginalTableViewDataSource,APPaginalTableViewDelegate>

	- (NSUInteger)numberOfElementsInPaginalTableView:(APPaginalTableView *)paginalTableView{
	    return 10;
	}
-

	- (UIView *)paginalTableView:(APPaginalTableView *)paginalTableView collapsedViewAtIndex:(NSUInteger)index{
	    return [self createCollapsedViewAtIndex:index];
	}

-
	
	
	- (UIView *)paginalTableView:(APPaginalTableView *)paginalTableView expandedViewAtIndex:(NSUInteger)index{
	    return [self createExpandedViewAtIndex:index];
	}
-

	- (BOOL)paginalTableView:(APPaginalTableView *)paginalTableView
	      openElementAtIndex:(NSUInteger)index
	      onChangeHeightFrom:(CGFloat)initialHeight
	                toHeight:(CGFloat)finalHeight{
	    [self.navigationController setNavigationBarHidden:NO animated:YES];
	    BOOL open = tableview.isExpandedState;
	    APPaginalTableViewElement *element = [paginalTableView elementAtIndex:index];
	    
	    if (initialHeight > finalHeight) { //open
	        open = finalHeight > element.expandedHeight * 0.8f;
	    }
	    else if (initialHeight < finalHeight) { //close
	
	        open = finalHeight > element.expandedHeight * 0.2f;
	    }
	
	    return open;
	
	}
	
	
	
	
选择

	- (void)paginalTableView:(APPaginalTableView *)paginalTableView didSelectRowAtIndex:(NSUInteger)index
	{
	    [self.navigationController setNavigationBarHidden:YES animated:YES];
	    [paginalTableView openElementAtIndex:index completion:nil animated:YES];
	}





//设置cell内容

	- (UIView *)createCollapsedViewAtIndex:(NSUInteger)index
	{
	    UILabel *labelCollapsed = [[UILabel alloc] initWithFrame:CGRectMake(10.f, 0.f, 150.f, 50.f)];
	    labelCollapsed.text = [NSString stringWithFormat:@"Collapsed View %d", index];
	    
	    UIView *collapsedView = [[UIView alloc] initWithFrame:CGRectMake(0.f, 0.f, self.view.bounds.size.width, 80.f)];
	    collapsedView.backgroundColor = [UIColor colorWithRed:0.1f  green:0.3f+ (index * 0.1f) blue:0.7f alpha:1.f];
	    collapsedView.autoresizingMask = UIViewAutoresizingFlexibleHeight;
	    [collapsedView addSubview:labelCollapsed];
	    
	    return collapsedView;
	}

//设置展开view

	- (UIView *)createExpandedViewAtIndex:(NSUInteger)index
	{
	    UILabel *labelExpanded = [[UILabel alloc] initWithFrame:CGRectMake(30.f, 30.f, 150.f, 50.f)];
	    labelExpanded.text = [NSString stringWithFormat:@"Expanded View %d", index];
	    
	    UIView *expandedView = [[UIView alloc] initWithFrame:self.view.bounds];
	    expandedView.backgroundColor = [UIColor colorWithRed:0.f green:0.8f - (index * 0.08f) blue:0.2f + (index * 0.08f) alpha:1.f];
	    [expandedView addSubview:labelExpanded];
	    
	    
	    
	    return expandedView;
	}