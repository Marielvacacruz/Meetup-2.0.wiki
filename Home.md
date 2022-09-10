Welcome to the Meetup-2.0 wiki!


#  Current CRUD Features

## User
    The clone currently allows a user to:
        - Log in
        - Sign up
        - Explore groups
        - Use the DEMO USER login

## Groups
    As a logged in user you can:
        - Create a new group
        - View the groups you created or groups you've joined
        - Edit groups you created
        - Delete groups you created

## Membership
    A logged in user can:
        - Join a group (status will be pending but group will be added to 'my groups')
        - View members with non pending status in each group by clicking on individual groups
        - Leave a group (this will delete the users membership)

# Code Implementation:
     I was particularly proud of this code block because it required several conditional renderings which included if the user had joined any groups at all, owned the group (created it) or was a member of the group but not the 'host' or 'co-host'. Each of these conditions, when met caused different elements to show up. A user with NO GROUPS joined gets a message with a link to check out groups, a user who owns the group can EDIT and DELETE, if they do not own the group they can LEAVE the group. 

`function MyGroups() {
    const dispatch = useDispatch();
    const history = useHistory();

    const myGroups = useSelector((state) => Object.values(state.groupState));

    //might use the code below for later features
    //const status = useSelector((state)  =>  state.membersState[`${currentUser.id}`].Membership.status);

    let element
       //if current user render logout button & ProfileButton component
    if(myGroups.length === 0) {
        element = (<div className="no-groups-div">
            <h2 className="no-groups-text">Looks like you haven't joined any groups</h2>
            <Link className="group-link" to='/groups'>check some out here!</Link>
            </div>)
    }

    //set messages for successful res or errors
    const [message, setMessage] = useState('');


    useEffect(() => {
        dispatch(getUserGroups())
    },[dispatch, message]);

    const currentUser = useSelector(state => state.session.user);

    //if current user is logged out, redirect
    if(!currentUser) return (<Redirect to='/'/>);


    //if group card is clicked send user to group details page
    const handleClick = (groupId) => {
        history.push(`/groups/${groupId}`)
    };

    return (
        <div className='groups-page'>
            <h2 className='group-title'>My groups</h2>
            {message && (<div className="message-display">{message}</div>)}
            {element}
            <div className='all-groups-container'>
                {myGroups.map(group => (
                <div key={group.id}>
                    <div key={group.id} onClick={() => handleClick(group.id)}>
                        <GroupCard group={group}/>
                    </div>
                    {currentUser.id  === group.organizerId &&
                    <>
                        <button onClick={() => {
                            return dispatch(deleteGroupThunk(group.id))
                                    .then(async (res) => {
                                        if(res.statusCode === 200) setMessage(res.message)
                                    })
                                    .catch(async (res) => {
                                        const data = await res.json();
                                        setMessage(data.message)
                            })
                         }} className="delete-group-button">
                            delete
                        </button>
                        <Link to={`/${group.id}/edit`} className="edit-group-link">edit</Link>
                    </>
                    }
                    {currentUser.id !== group.organizerId &&
                    <>
                        <button className="leave-group-button" onClick={() => {
                            return dispatch(leaveGroup(group.id, currentUser.id))
                            .then(async (res) => {
                                setMessage(res.message)
                            })
                            .catch(async (res) => {
                                const data = await res.json();
                                setMessage(data.message)
                            })
                            }}>
                                leave group
                        </button>
                    </>
                    }
                </div>
                ))}
            </div>
        </div>
    );
};`



# Future Features

This clone is a work in progress, these features will be available in the future...

-  CRUD actions for Events
-  CRUD actions for Images (photos belonging to group and events)
-  CRUD actions for Attendance to an event
-  CRUD actions for Venues
-  Search events near you with interactive map
-  Second step to confirm group deletion