```{
	entities: {
		users: {
			24: {
				id: 24,
				username: "jeanha124",
				display_name: "Jean Ha",
				email: "jeanha124@email.com"
				photoId: [4],
				albumId: [],
			}
			
			5: {
				id: 5,
				username: "aUsername1",
				display_name: "User Name"
				email: "user_name@email.com",
				photoId: [56],
				albumId: [6],
			}
		}
		photos: {
			4: {
				id: 4,
				ownerId: 24,
				albumId: null,
				title: "Photo"
				description: null,
				imgUrl: "12ef4g5h.png"
			}
			56: {
				id: 56,
				ownerId: 5,
				albumId: 6,
				title: "Park"
				description: "In the park",
				imgUrl: "parks.png"
			}
		albums: {
			6: {
				id: 6,
				ownerId: 5,
				title: "SummerTime"
			}
		}	
		comments: {
			34: {
				id: 34,
				authorId: 5,
				parentCommentId: null,
				title: "Wow",
				body: "The picture was taken well. It looks amazing, I just had to comment."
			}
		}
		tags: {
			1: {
				id: 1,
				authorId: 5,
				photoId: 56,
				tagee_id: null
			}
		}	
	},
		ui: {
			loading: true/false
		},
		errors: {
			login: ["Incorrect username/password combination"],
			photoUpload: ["Title cannot be blank"],
			albums: ["Title cannot be blank"],
		},
		session: { currentUserId: 24 }	
	}
}                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           
```                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             